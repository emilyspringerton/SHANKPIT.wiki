Welcome to the SHANKPIT wiki!
# Code Intelligence for Monorepos: Vector-Based Context Management

## The Problem

Imagine you have a monorepo like ShankPit with:
- Multiple packages (`common/`, `simulation/`, `client/`)
- Dozens of interconnected files (`protocol.h`, `physics.h`, `local_game.h`, `main.c`)
- Cross-file dependencies and variable references
- Build errors that span multiple files

When you ask an LLM "Why isn't `jump_timer` defined?" - it needs context from:
1. Where it's declared (`protocol.h`)
2. Where it's used (`local_game.h`, `main.c`)
3. Related physics constants (`EYE_HEIGHT`, `JUMP_COOLDOWN`)
4. Historical fixes you've already made

**Traditional approach**: Paste entire files → hit token limits, slow responses, expensive.

**Our solution**: Build a semantic code graph using hierarchical vectors and attention, creating a "living codebase memory" that learns from every query.

## Architecture: Code as a Knowledge Graph

```
         [MONOREPO ROOT]
              /    \
      [Common]  [Simulation]
        /  \        |
   [protocol.h] [physics.h] [local_game.h]
       |           |            |
   [PlayerState] [EYE_HEIGHT] [local_init]
       |           |            |
   [jump_timer] [GRAVITY]  [local_update]
```

Each node stores:
- **Vector embedding** of the code/symbol
- **File path** and line numbers
- **Dependencies** (what it references/is referenced by)
- **Access patterns** (attention mechanism)
- **Fix history** (what worked before)

## Implementation

### Setup

```python
!pip install openai faiss-cpu sentence-transformers tree-sitter anthropic gitpython

import os
from google.colab import userdata
os.environ['OPENAI_API_KEY'] = userdata.get('OPENAI_API_KEY')
```

### Core: Code-Aware Vector Node

```python
import numpy as np
from dataclasses import dataclass, field
from typing import List, Dict, Optional, Set
from datetime import datetime
import hashlib
import re

@dataclass
class CodeSymbol:
    """Represents a code entity (function, struct, variable, etc.)"""
    name: str
    symbol_type: str  # 'function', 'struct', 'variable', 'macro', 'typedef'
    file_path: str
    line_start: int
    line_end: int
    content: str  # The actual code
    
    # Context
    package: str  # 'common', 'simulation', 'client'
    dependencies: Set[str] = field(default_factory=set)  # What this uses
    dependents: Set[str] = field(default_factory=set)    # What uses this
    
    # Metadata
    language: str = "c"
    scope: str = "global"  # 'global', 'static', 'local'
    
    def full_name(self) -> str:
        """Unique identifier"""
        return f"{self.package}:{self.file_path}:{self.name}"


@dataclass
class CodeFix:
    """Historical fix that worked"""
    issue_description: str
    files_modified: List[str]
    symbols_changed: List[str]
    fix_description: str
    timestamp: datetime
    success_score: float = 1.0  # How well did this fix work?


@dataclass  
class CodeContext:
    """Rich context for a code query"""
    query: str
    relevant_symbols: List[CodeSymbol]
    relevant_fixes: List[CodeFix]
    file_snapshots: Dict[str, str]  # file_path -> content
    build_errors: List[str]
    suggested_actions: List[str]


class CodeVectorNode:
    """Enhanced node for code knowledge"""
    def __init__(
        self, 
        symbol: Optional[CodeSymbol], 
        query: str,
        response: str,
        embedding: np.ndarray,
        node_id: int,
        context: Optional[CodeContext] = None
    ):
        self.node_id = node_id
        self.symbol = symbol  # The code entity this is about
        self.query = query
        self.response = response
        self.embedding = embedding
        self.context = context
        self.timestamp = datetime.now()
        
        # Attention
        self.access_count = 0
        self.fix_success_rate = 0.0
        self.compilation_fixes = 0  # How many times this helped fix builds
        
        # Dependency tracking
        self.related_nodes: Set[int] = set()  # Other nodes about related symbols
        
        # Merkle hash
        self.hash = self._compute_hash()
    
    def _compute_hash(self) -> str:
        content = f"{self.query}|{self.response}"
        if self.symbol:
            content += f"|{self.symbol.full_name()}|{self.symbol.content}"
        return hashlib.sha256(content.encode()).hexdigest()[:16]
    
    def get_attention_score(self) -> float:
        """Compute importance based on usage and success"""
        base = np.log1p(self.access_count) * 2.0
        success_boost = self.fix_success_rate * 5.0
        compilation_boost = self.compilation_fixes * 3.0
        return base + success_boost + compilation_boost


class MonorepoCodeCache:
    """
    Intelligent code context cache for monorepos.
    Learns from fixes, tracks dependencies, suggests solutions.
    """
    
    def __init__(
        self,
        repo_path: str,
        similarity_threshold: float = 0.80,
        embedding_model: str = 'all-MiniLM-L6-v2'
    ):
        from sentence_transformers import SentenceTransformer
        import faiss
        
        self.repo_path = repo_path
        self.similarity_threshold = similarity_threshold
        
        # Embedding
        self.encoder = SentenceTransformer(embedding_model)
        self.embedding_dim = self.encoder.get_sentence_embedding_dimension()
        self.index = faiss.IndexFlatIP(self.embedding_dim)
        
        # Storage
        self.nodes: List[CodeVectorNode] = []
        self.symbol_registry: Dict[str, CodeSymbol] = {}  # full_name -> symbol
        self.file_cache: Dict[str, str] = {}  # file_path -> content
        self.fix_history: List[CodeFix] = []
        
        # Dependency graph
        self.dependency_graph: Dict[str, Set[str]] = {}  # symbol -> dependencies
        
        # LLM client
        from openai import OpenAI
        self.client = OpenAI()
        
        # Stats
        self.stats = {
            'queries': 0,
            'cache_hits': 0,
            'successful_fixes': 0,
            'build_fixes': 0
        }
        
        # Index the codebase
        self._index_codebase()
    
    def _normalize_embedding(self, emb: np.ndarray) -> np.ndarray:
        norm = np.linalg.norm(emb)
        return emb / norm if norm > 0 else emb
    
    def _embed_text(self, text: str) -> np.ndarray:
        emb = self.encoder.encode(text, convert_to_numpy=True)
        return self._normalize_embedding(emb)
    
    def _index_codebase(self):
        """Scan repository and extract code symbols"""
        print(f"🔍 Indexing codebase at {self.repo_path}...")
        
        # Walk through source files
        for root, dirs, files in os.walk(self.repo_path):
            # Skip build directories
            dirs[:] = [d for d in dirs if d not in ['build', 'bin', 'release_client', '.git']]
            
            for file in files:
                if file.endswith(('.c', '.h', '.cpp', '.hpp')):
                    file_path = os.path.join(root, file)
                    rel_path = os.path.relpath(file_path, self.repo_path)
                    
                    # Read file
                    try:
                        with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                            content = f.read()
                            self.file_cache[rel_path] = content
                            
                        # Extract symbols
                        self._extract_symbols(rel_path, content)
                    except Exception as e:
                        print(f"⚠️  Error reading {rel_path}: {e}")
        
        print(f"✅ Indexed {len(self.symbol_registry)} symbols from {len(self.file_cache)} files")
    
    def _extract_symbols(self, file_path: str, content: str):
        """Extract functions, structs, variables from C/C++ code"""
        lines = content.split('\n')
        
        # Determine package
        package = "unknown"
        if "common/" in file_path:
            package = "common"
        elif "simulation/" in file_path:
            package = "simulation"
        elif "client/" in file_path:
            package = "client"
        
        # Extract structs
        struct_pattern = r'typedef\s+struct\s*{[^}]+}\s*(\w+);'
        for match in re.finditer(struct_pattern, content, re.MULTILINE | re.DOTALL):
            name = match.group(1)
            start_line = content[:match.start()].count('\n')
            end_line = content[:match.end()].count('\n')
            
            symbol = CodeSymbol(
                name=name,
                symbol_type='struct',
                file_path=file_path,
                line_start=start_line,
                line_end=end_line,
                content=match.group(0),
                package=package
            )
            self.symbol_registry[symbol.full_name()] = symbol
        
        # Extract #defines
        define_pattern = r'#define\s+(\w+)\s+(.+)'
        for match in re.finditer(define_pattern, content):
            name = match.group(1)
            line_num = content[:match.start()].count('\n')
            
            symbol = CodeSymbol(
                name=name,
                symbol_type='macro',
                file_path=file_path,
                line_start=line_num,
                line_end=line_num,
                content=match.group(0),
                package=package
            )
            self.symbol_registry[symbol.full_name()] = symbol
        
        # Extract functions
        func_pattern = r'(\w+)\s+(\w+)\s*\([^)]*\)\s*{'
        for match in re.finditer(func_pattern, content):
            return_type = match.group(1)
            name = match.group(2)
            
            # Skip if it's a keyword
            if return_type in ['if', 'while', 'for', 'switch']:
                continue
            
            start_line = content[:match.start()].count('\n')
            
            # Find matching closing brace (simplified)
            brace_count = 1
            pos = match.end()
            while pos < len(content) and brace_count > 0:
                if content[pos] == '{':
                    brace_count += 1
                elif content[pos] == '}':
                    brace_count -= 1
                pos += 1
            
            end_line = content[:pos].count('\n')
            func_content = content[match.start():pos]
            
            symbol = CodeSymbol(
                name=name,
                symbol_type='function',
                file_path=file_path,
                line_start=start_line,
                line_end=end_line,
                content=func_content,
                package=package
            )
            self.symbol_registry[symbol.full_name()] = symbol
        
        # Extract struct members (like jump_timer in PlayerState)
        member_pattern = r'(int|float|char|double|void)\s+(\w+);'
        current_struct = None
        in_struct = False
        
        for i, line in enumerate(lines):
            if 'typedef struct' in line:
                in_struct = True
            elif in_struct and '}' in line:
                in_struct = False
                # Get struct name
                struct_match = re.search(r'}\s*(\w+);', line)
                if struct_match:
                    current_struct = struct_match.group(1)
            elif in_struct:
                member_match = re.match(r'\s*' + member_pattern, line)
                if member_match and current_struct:
                    member_type = member_match.group(1)
                    member_name = member_match.group(2)
                    
                    full_name = f"{current_struct}.{member_name}"
                    symbol = CodeSymbol(
                        name=full_name,
                        symbol_type='struct_member',
                        file_path=file_path,
                        line_start=i,
                        line_end=i,
                        content=line.strip(),
                        package=package,
                        scope=current_struct
                    )
                    self.symbol_registry[symbol.full_name()] = symbol
    
    def find_symbol(self, name: str) -> List[CodeSymbol]:
        """Find symbols by name (supports partial matching)"""
        matches = []
        for full_name, symbol in self.symbol_registry.items():
            if name in symbol.name or name in full_name:
                matches.append(symbol)
        return matches
    
    def analyze_dependencies(self, symbol: CodeSymbol) -> Set[str]:
        """Find what this symbol depends on"""
        deps = set()
        
        # Search content for other symbol references
        for other_name, other_symbol in self.symbol_registry.items():
            if other_symbol == symbol:
                continue
            
            # Simple check: is other symbol's name in this symbol's code?
            if other_symbol.name in symbol.content:
                deps.add(other_name)
                
                # Bidirectional
                if other_name not in self.dependency_graph:
                    self.dependency_graph[other_name] = set()
                self.dependency_graph[other_name].add(symbol.full_name())
        
        return deps
    
    def query_code(
        self,
        query: str,
        build_error: Optional[str] = None,
        model: str = "gpt-4"
    ) -> tuple[str, bool, CodeContext]:
        """
        Intelligent code query with context gathering
        """
        self.stats['queries'] += 1
        
        # Extract mentioned symbols from query
        mentioned_symbols = []
        for symbol_name, symbol in self.symbol_registry.items():
            if symbol.name.lower() in query.lower():
                mentioned_symbols.append(symbol)
        
        # Generate query embedding
        query_embedding = self._embed_text(query)
        
        # Search for similar past queries
        if len(self.nodes) > 0:
            similarities, indices = self.index.search(
                query_embedding.reshape(1, -1).astype('float32'),
                k=min(5, len(self.nodes))
            )
            
            best_similarity = similarities[0][0]
            if best_similarity >= self.similarity_threshold:
                # Cache hit!
                best_node = self.nodes[indices[0][0]]
                best_node.access_count += 1
                
                self.stats['cache_hits'] += 1
                
                print(f"✅ CACHE HIT (similarity: {best_similarity:.3f})")
                print(f"   Original query: '{best_node.query}'")
                print(f"   Symbol: {best_node.symbol.name if best_node.symbol else 'N/A'}")
                
                return best_node.response, True, best_node.context
        
        # Cache miss - build context and query LLM
        print(f"🔴 CACHE MISS - Building context and querying {model}...")
        
        context = self._build_context(query, mentioned_symbols, build_error)
        response = self._query_llm_with_context(query, context, model)
        
        # Store in cache
        self._add_to_cache(query, response, query_embedding, mentioned_symbols, context)
        
        return response, False, context
    
    def _build_context(
        self,
        query: str,
        symbols: List[CodeSymbol],
        build_error: Optional[str]
    ) -> CodeContext:
        """Gather relevant context for the query"""
        
        relevant_symbols = symbols.copy()
        relevant_files = {}
        relevant_fixes = []
        
        # Expand to dependencies
        for symbol in symbols:
            deps = self.analyze_dependencies(symbol)
            for dep_name in list(deps)[:5]:  # Limit to top 5
                if dep_name in self.symbol_registry:
                    relevant_symbols.append(self.symbol_registry[dep_name])
        
        # Get file contents
        for symbol in relevant_symbols:
            if symbol.file_path not in relevant_files:
                relevant_files[symbol.file_path] = self.file_cache.get(symbol.file_path, "")
        
        # Find relevant historical fixes
        for fix in self.fix_history[-10:]:  # Last 10 fixes
            # Check if any mentioned symbol was involved in this fix
            for symbol in symbols:
                if symbol.name in fix.symbols_changed or symbol.file_path in fix.files_modified:
                    relevant_fixes.append(fix)
                    break
        
        # Build error context
        errors = [build_error] if build_error else []
        
        # Suggest actions based on query type
        suggestions = []
        if "not defined" in query.lower() or "undeclared" in query.lower():
            suggestions.append("Check if symbol is declared in header files")
            suggestions.append("Verify #include statements")
            suggestions.append("Check for typos in variable names")
        elif "linker error" in query.lower():
            suggestions.append("Check if implementation exists")
            suggestions.append("Verify library linking")
        
        return CodeContext(
            query=query,
            relevant_symbols=relevant_symbols,
            relevant_fixes=relevant_fixes,
            file_snapshots=relevant_files,
            build_errors=errors,
            suggested_actions=suggestions
        )
    
    def _query_llm_with_context(
        self,
        query: str,
        context: CodeContext,
        model: str
    ) -> str:
        """Query LLM with rich codebase context"""
        
        # Build context-rich prompt
        prompt = f"""You are a code assistant analyzing a C/C++ monorepo.

USER QUERY: {query}

RELEVANT SYMBOLS FOUND:
"""
        
        for symbol in context.relevant_symbols[:10]:  # Limit context
            prompt += f"\n--- {symbol.symbol_type.upper()}: {symbol.name} ---\n"
            prompt += f"File: {symbol.file_path} (lines {symbol.line_start}-{symbol.line_end})\n"
            prompt += f"Package: {symbol.package}\n"
            prompt += f"```c\n{symbol.content[:500]}\n```\n"  # Truncate long code
        
        if context.build_errors:
            prompt += f"\n\nBUILD ERRORS:\n" + "\n".join(context.build_errors)
        
        if context.relevant_fixes:
            prompt += f"\n\nRELEVANT PAST FIXES:\n"
            for fix in context.relevant_fixes[:3]:
                prompt += f"- {fix.issue_description} → {fix.fix_description}\n"
        
        if context.suggested_actions:
            prompt += f"\n\nSUGGESTED CHECKS:\n" + "\n".join(f"- {s}" for s in context.suggested_actions)
        
        prompt += "\n\nProvide a clear, actionable answer with specific file/line references."
        
        response = self.client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": prompt}],
            temperature=0.3  # Lower temp for code
        )
        
        return response.choices[0].message.content
    
    def _add_to_cache(
        self,
        query: str,
        response: str,
        embedding: np.ndarray,
        symbols: List[CodeSymbol],
        context: CodeContext
    ):
        """Add query to cache"""
        primary_symbol = symbols[0] if symbols else None
        
        node = CodeVectorNode(
            symbol=primary_symbol,
            query=query,
            response=response,
            embedding=embedding,
            node_id=len(self.nodes),
            context=context
        )
        
        self.nodes.append(node)
        self.index.add(embedding.reshape(1, -1).astype('float32'))
        
        print(f"💾 Cached response (total: {len(self.nodes)} queries)")
    
    def record_fix(
        self,
        issue: str,
        files_modified: List[str],
        symbols_changed: List[str],
        fix_description: str,
        success: bool = True
    ):
        """Record a successful fix for future reference"""
        fix = CodeFix(
            issue_description=issue,
            files_modified=files_modified,
            symbols_changed=symbols_changed,
            fix_description=fix_description,
            timestamp=datetime.now(),
            success_score=1.0 if success else 0.0
        )
        
        self.fix_history.append(fix)
        
        if success:
            self.stats['successful_fixes'] += 1
            
            # Update related nodes
            for node in self.nodes:
                if node.symbol and node.symbol.name in symbols_changed:
                    node.compilation_fixes += 1
        
        print(f"📝 Recorded fix: {fix_description}")
    
    def get_stats(self) -> dict:
        """Get cache statistics"""
        hit_rate = (self.stats['cache_hits'] / self.stats['queries'] * 100
                   if self.stats['queries'] > 0 else 0)
        
        return {
            **self.stats,
            'hit_rate_percent': round(hit_rate, 2),
            'total_symbols': len(self.symbol_registry),
            'total_files': len(self.file_cache),
            'cached_queries': len(self.nodes),
            'fixes_recorded': len(self.fix_history)
        }
```

### Example 1: Debugging Undefined Variables

```python
# Initialize cache with your monorepo
cache = MonorepoCodeCache(
    repo_path="/content/drive/MyDrive/SHANKPIT"
)

# Simulate a build error
build_error = """
main.c:245: error: 'jump_timer' undeclared (first use in this function)
     if (p->jump_timer == 0) { 
         ^~~~~~~~~~
"""

response, cached, context = cache.query_code(
    query="Why is jump_timer not defined?",
    build_error=build_error,
    model="gpt-4"
)

print("\n" + "="*80)
print("🤖 RESPONSE:")
print("="*80)
print(response)

print("\n" + "="*80)
print("📋 CONTEXT GATHERED:")
print("="*80)
print(f"Relevant symbols: {len(context.relevant_symbols)}")
for symbol in context.relevant_symbols[:5]:
    print(f"  - {symbol.name} ({symbol.symbol_type}) in {symbol.file_path}")

# Record the fix
cache.record_fix(
    issue="jump_timer undeclared in main.c",
    files_modified=["packages/common/protocol.h"],
    symbols_changed=["jump_timer", "PlayerState"],
    fix_description="Added 'int jump_timer;' to PlayerState struct in protocol.h",
    success=True
)
```

### Example 2: Understanding Cross-File Dependencies

```python
# Query about EYE_HEIGHT
response, cached, context = cache.query_code(
    query="Where is EYE_HEIGHT defined and how is it used?"
)

print(response)

# Show dependency graph
eye_height_symbols = cache.find_symbol("EYE_HEIGHT")
if eye_height_symbols:
    symbol = eye_height_symbols[0]
    deps = cache.analyze_dependencies(symbol)
    
    print(f"\n🔗 EYE_HEIGHT dependencies:")
    print(f"   Defined in: {symbol.file_path}:{symbol.line_start}")
    print(f"   Used by {len(deps)} other symbols:")
    for dep_name in list(deps)[:10]:
        dep_symbol = cache.symbol_registry[dep_name]
        print(f"     - {dep_symbol.name} in {dep_symbol.file_path}")
```

### Example 3: Learning from Fix History

```python
# Simulate multiple fixes
cache.record_fix(
    issue="Missing include for protocol.h",
    files_modified=["client/src/main.c"],
    symbols_changed=["PlayerState"],
    fix_description="Added #include \"../../../packages/common/protocol.h\"",
    success=True
)

cache.record_fix(
    issue="Incorrect vector calculation",
    files_modified=["simulation/local_game.h"],
    symbols_changed=["local_update"],
    fix_description="Fixed yaw angle calculation: rad = -p->yaw * 0.0174533f",
    success=True
)

# Now ask about similar issue
response, cached, context = cache.query_code(
    query="I'm getting linker errors for PlayerState. How do I fix this?"
)

print(response)
print(f"\n📚 Leveraged {len(context.relevant_fixes)} past fixes")
```

### Visualization: Codebase Knowledge Graph

```python
import networkx as nx
import matplotlib.pyplot as plt
from matplotlib.patches import Rectangle

def visualize_code_graph(cache: MonorepoCodeCache, focus_file: str = None):
    """Visualize symbol dependencies as a graph"""
    
    G = nx.DiGraph()
    
    # Add nodes (symbols)
    colors = {
        'function': '#3498db',
        'struct': '#e74c3c',
        'macro': '#f39c12',
        'struct_member': '#9b59b6'
    }
    
    symbols_to_show = list(cache.symbol_registry.values())
    if focus_file:
        symbols_to_show = [s for s in symbols_to_show if focus_file in s.file_path]
    
    symbols_to_show = symbols_to_show[:50]  # Limit for readability
    
    for symbol in symbols_to_show:
        G.add_node(
            symbol.name,
            type=symbol.symbol_type,
            file=symbol.file_path,
            color=colors.get(symbol.symbol_type, '#95a5a6')
        )
    
    # Add edges (dependencies)
    for symbol in symbols_to_show:
        deps = cache.analyze_dependencies(symbol)
        for dep_name in deps:
            dep_symbol = cache.symbol_registry.get(dep_name)
            if dep_symbol and dep_symbol in symbols_to_show:
                G.add_edge(symbol.name, dep_symbol.name)
    
    # Layout
    plt.figure(figsize=(16, 12))
    pos = nx.spring_layout(G, k=2, iterations=50)
    
    # Draw nodes by type
    for symbol_type, color in colors.items():
        nodes = [n for n, d in G.nodes(data=True) if d.get('type') == symbol_type]
        nx.draw_networkx_nodes(G, pos, nodelist=nodes, node_color=color, 
                              node_size=800, label=symbol_type, alpha=0.9)
    
    # Draw edges
    nx.draw_networkx_edges(G, pos, alpha=0.3, arrows=True, arrowsize=20)
    
    # Labels
    labels = {n: n for n in G.nodes()}
    nx.draw_networkx_labels(G, pos, labels, font_size=8, font_weight='bold')
    
    plt.title(f"Code Dependency Graph{f' - {focus_file}' if focus_file else ''}", fontsize=16)
    plt.legend(loc='upper left')
    plt.axis('off')
    plt.tight_layout()
    plt.show()
    
    print(f"\n📊 Graph Stats:")
    print(f"   Nodes (symbols): {G.number_of_nodes()}")
    print(f"   Edges (dependencies): {G.number_of_edges()}")
    print(f"   Strongly connected components: {nx.number_strongly_connected_components(G)}")

# Visualize
visualize_code_graph(cache, focus_file="protocol.h")
```

## Real-World Workflow

```python
# 1. Initialize cache
cache = MonorepoCodeCache("/content/drive/MyDrive/SHANKPIT")

# 2. Build fails
build_error = """
Linking CXX executable shankpit.exe
undefined reference to `local_update'
collect2: error: ld returned 1 exit status
"""

# 3. Query with error
response, cached, ctx = cache.query_code(
    "Why can't linker find local_update?",
    build_error=build_error
)

# Response might be:
# "The function local_update is declared in local_game.h but 
#  main.c isn't including it. Add: #include 
#  \"../../../packages/simulation/local_game.h\" to main.c at line 14"

# 4. Apply fix and record
cache.record_fix(
    issue=build_error,
    files_modified=["client/src/main.c"],
    symbols_changed=["local_update"],
    fix_description="Added #include for local_game.h",
    success=True
)

# 5. Next time similar issue happens - instant cache hit!
```

## Benefits for Monorepos

### 1. **Context-Aware Answers**
- Knows entire file structure
- Understands cross-package dependencies
- Tracks symbol usage across codebase

### 2. **Learning from Fixes**
- Records what worked
- Suggests similar solutions
- Prevents repeated mistakes

### 3. **Efficient Token Usage**
- Only sends relevant code to LLM
- Caches common questions
- Smart context pruning

### 4. **Dependency Intelligence**
- Automatic dependency discovery
- Impact analysis ("what breaks if I change this?")
- Refactoring assistance

### 5. **Build Error Resolution**
- Pattern matches against past fixes
- Provides file:line specificity
- Suggests exact code changes

## Advanced Features to Add

1. **Git Integration**: Track fixes across commits
2. **AST Parsing**: Use Tree-sitter for perfect symbol extraction
3. **Multi-Language**: Support Python, TypeScript, etc.
4. **CI/CD Integration**: Auto-cache build failures
5. **Team Learning**: Share fix database across team

## Conclusion

By combining hierarchical vectors, attention mechanisms, and code-specific context, we've created an intelligent assistant that:
- **Understands