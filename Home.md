Welcome to the SHANKPIT wiki!

golden spirit stick:

`SHANKPIT BUILD 178 CONSTRUCT
--- FILE START: packages/common/protocol.h ---
#ifndef PROTOCOL_H
#define PROTOCOL_H

#define MAX_CLIENTS 70
#define MAX_WEAPONS 5
#define MAX_PROJECTILES 1024
#define LAG_HISTORY 64

#define PACKET_CONNECT 0
#define PACKET_USERCMD 1
#define PACKET_SNAPSHOT 2
#define PACKET_WELCOME  3

#define STATE_ALIVE 0
#define STATE_DEAD  1
#define STATE_SPECTATOR 2

#define WPN_KNIFE 0
#define WPN_MAGNUM 1
#define WPN_AR 2
#define WPN_SHOTGUN 3
#define WPN_SNIPER 4

#define RELOAD_TIME_FULL 60      
#define RELOAD_TIME_TACTICAL 42  
#define SHIELD_REGEN_DELAY 180 

typedef struct {
    unsigned char type;
    unsigned char client_id;
    unsigned short sequence;
    unsigned int timestamp;
    unsigned char entity_count; 
} NetHeader;

typedef struct {
    unsigned int sequence;
    unsigned int timestamp;
    unsigned short msec;
    float fwd; float str;
    float yaw; float pitch;    
    unsigned int buttons;
    int weapon_idx;
} UserCmd;

#define BTN_JUMP   1
#define BTN_ATTACK 2
#define BTN_CROUCH 4
#define BTN_RELOAD 8
#define BTN_USE    16 

typedef struct {
    int id;
    int dmg; int rof; int cnt; float spr; int ammo_max;
} WeaponStats;

static const WeaponStats WPN_STATS[MAX_WEAPONS] = {
    {WPN_KNIFE,   200, 20, 1, 0.0f,  0},   
    {WPN_MAGNUM,  45, 25, 1, 0.0f,  6},   
    {WPN_AR,      20, 6,  1, 0.04f, 30},  
    {WPN_SHOTGUN, 64,  50, 8, 0.15f, 8},   
    {WPN_SNIPER,  101, 70, 1, 0.0f,  5}    
};

typedef struct {
    int active; float x, y, z; float vx, vy, vz; int owner_id;
} Projectile;

typedef struct {
    unsigned char id; 
    float x, y, z; float yaw, pitch;
    unsigned char current_weapon;
    unsigned char state;
    unsigned char health;
    unsigned char shield;
    unsigned char is_shooting;
    unsigned char crouching;
    float reward_feedback; 
    unsigned char ammo;
    unsigned char in_vehicle;
    unsigned char hit_feedback; 
} NetPlayer;

typedef struct {
    int version;
    float w_aggro;
    float w_strafe; float w_jump; float w_slide; float w_turret; float w_repel;      
} BotGenome;

typedef struct {
    int id;
    int active; int is_bot;
    float x, y, z; float vx, vy, vz; float yaw, pitch; int on_ground;
    float in_fwd;
    float in_strafe;
    int in_jump; int in_shoot; int in_reload; int crouching; int in_use;
    int current_weapon; int ammo[MAX_WEAPONS];
    int reload_timer; int attack_cooldown;
    int is_shooting; int jump_timer;
    int health; int shield; int shield_regen_timer; int state;
    int kills; int deaths; int hit_feedback; float recoil_anim;
    int in_vehicle;     
    int vehicle_cooldown;
    float accumulated_reward; 
    BotGenome brain;
    unsigned int last_hit_time;
    unsigned int respawn_time;
} PlayerState;

typedef struct {
    int active; unsigned int timestamp;
    float x, y, z;
    float vx, vy, vz;
} LagRecord;

typedef enum { MODE_DEATHMATCH=0, MODE_TDM=1, MODE_SURVIVAL=2, MODE_CTF=3, MODE_ODDBALL=4, MODE_LOCAL=98, MODE_NET=99, MODE_EVOLUTION=100 } GameMode;

typedef struct {
    PlayerState players[MAX_CLIENTS];
    Projectile projectiles[MAX_PROJECTILES];
    LagRecord history[MAX_CLIENTS][LAG_HISTORY];
    int server_tick;
    int game_mode;
    struct sockaddr_in clients[MAX_CLIENTS];
    int client_active[MAX_CLIENTS];
} ServerState;

#endif
--- FILE END: packages/common/protocol.h ---
--- FILE START: packages/common/physics.h ---
#ifndef PHYSICS_H
#define PHYSICS_H
#include <math.h>
#include <stdlib.h>
#include <stdio.h>
#include "protocol.h"

// --- TUNING ---
#define GRAVITY_FLOAT 0.025f 
#define GRAVITY_DROP 0.075f  
#define JUMP_FORCE 0.95f     
#define MAX_SPEED 0.95f      
#define FRICTION 0.15f      
#define ACCEL 0.6f          
#define STOP_SPEED 0.1f     
#define SLIDE_FRICTION 0.01f 
#define CROUCH_SPEED 0.35f  

// --- BUGGY TUNING ---
#define BUGGY_MAX_SPEED 2.5f    
#define BUGGY_ACCEL 0.08f       
#define BUGGY_FRICTION 0.03f    
#define BUGGY_GRAVITY 0.15f     

#define EYE_HEIGHT 2.59f    
#define PLAYER_WIDTH 0.97f  
#define PLAYER_HEIGHT 6.47f 
#define HEAD_SIZE 1.94f     
#define HEAD_OFFSET 2.42f   
#define MELEE_RANGE_SQ 250.0f 

void evolve_bot(PlayerState *loser, PlayerState *winner);
PlayerState* get_best_bot();

typedef struct { float x, y, z, w, h, d; } Box;

// --- THE BONEYARD (Phase 489: Compressed & Dense) ---
static Box map_geo[] = {
    {0.00, -2.00, 0.00, 1500.00, 4.00, 1500.00},
    {0.00, 30.00, 0.00, 40.00, 60.00, 40.00},
    {0.00, 62.00, 0.00, 60.00, 4.00, 60.00},
    {526.69, 32.01, -384.38, 22.98, 27.00, 35.12},
    {509.84, 14.36, -537.03, 20.82, 28.71, 37.77},
    {-346.11, 37.50, -415.62, 12.34, 24.39, 39.66},
    {464.05, 11.00, -362.24, 13.90, 22.01, 10.07},
    {8.55, 4.95, 579.26, 12.30, 9.91, 19.07},
    {-574.14, 42.92, -311.29, 10.49, 26.63, 38.53},
    {145.40, 12.01, -590.30, 15.34, 24.01, 21.10},
    {-547.66, 5.11, -556.99, 14.10, 10.23, 22.42},
    {454.48, 6.87, -124.31, 30.89, 13.74, 29.37},
    {359.63, 9.33, 131.32, 18.39, 18.67, 10.96},
    {494.03, 9.59, -452.03, 17.99, 19.18, 30.70},
    {-212.29, 23.31, -337.79, 26.43, 13.60, 18.45},
    {422.66, 25.27, 203.92, 28.02, 23.31, 38.07},
    {-240.93, 21.74, 490.36, 18.67, 15.92, 34.78},
    {1.18, 20.55, 60.10, 20.39, 8.19, 29.71},
    {12.63, 12.48, -579.33, 34.74, 24.96, 26.82},
    {433.00, 3.74, 461.07, 28.13, 7.49, 26.11},
    {112.22, 10.02, -318.04, 30.17, 20.04, 28.48},
    {391.63, 3.41, 500.27, 38.55, 6.83, 17.44},
    {-420.29, 29.55, -234.60, 21.01, 11.17, 32.00},
    {-263.07, 2.52, -213.72, 16.98, 5.04, 10.22},
    {427.22, 7.66, 436.54, 11.35, 15.32, 39.72},
    {223.56, 14.16, 506.04, 39.80, 28.31, 21.17},
    {347.27, 3.01, 515.05, 37.56, 6.02, 32.38},
    {-400.43, 4.22, 331.00, 27.28, 8.45, 38.31},
    {-278.25, 4.86, -344.64, 12.88, 9.73, 35.03},
    {-56.57, 9.74, 478.42, 22.21, 19.47, 25.45},
    {-147.35, 8.03, -242.80, 26.51, 16.06, 25.58},
    {60.79, 5.74, -10.38, 22.24, 11.48, 17.42},
    {-64.65, 14.33, 195.13, 29.48, 28.67, 38.27},
    {220.06, 25.34, -11.55, 39.33, 18.28, 33.74},
    {413.90, 7.42, 392.86, 25.77, 14.84, 33.91},
    {-477.11, 35.31, -453.18, 35.08, 28.00, 17.00},
    {-132.24, 26.25, -71.04, 38.96, 21.92, 18.36},
    {176.92, 8.51, 225.74, 37.09, 17.02, 17.72},
    {-61.02, 7.12, -492.72, 14.85, 14.24, 11.45},
    {492.10, 6.53, -475.63, 37.37, 13.05, 27.97},
    {-206.36, 3.33, -307.21, 14.06, 6.65, 12.71},
    {105.26, 10.76, -290.45, 29.54, 21.52, 31.89},
    {260.18, 4.61, -98.83, 19.21, 9.22, 29.58},
    {209.14, 11.76, 61.93, 18.46, 23.51, 15.51},
    {-524.76, 10.87, 421.32, 34.48, 21.74, 10.62},
    {-108.22, 3.60, -597.69, 38.44, 7.21, 27.85},
    {-441.38, 13.98, 50.43, 27.73, 27.96, 19.39},
    {-534.81, 13.51, 176.87, 10.11, 27.02, 26.98},
    {-494.15, 8.38, -121.60, 15.92, 16.75, 19.11},
    {-293.42, 12.87, 485.44, 33.87, 25.75, 29.92},
    {-153.51, 8.25, 231.20, 25.69, 16.50, 25.26},
    {438.89, 6.71, -370.68, 37.74, 13.42, 26.42},
    {-483.07, 5.28, -518.88, 34.50, 10.56, 35.00},
    {-197.72, 11.04, 172.50, 21.09, 22.07, 24.49},
    {233.58, 5.62, -529.42, 16.57, 11.24, 12.05},
    {337.38, 2.75, 451.53, 30.71, 5.50, 14.88},
    {224.17, 6.38, 76.38, 22.67, 12.76, 30.08},
    {307.63, 7.71, -201.87, 31.97, 15.42, 19.68},
    {167.81, 9.57, -421.86, 27.87, 19.14, 12.69},
    {549.50, 3.89, 69.38, 31.17, 7.79, 34.61},
    {244.09, 8.64, -173.56, 23.94, 17.27, 10.69},
    {33.06, 20.96, 287.42, 37.56, 10.45, 24.82},
    {356.18, 29.13, -464.15, 15.72, 20.94, 15.83},
    {186.93, 21.07, 250.25, 27.99, 18.09, 38.26},
    {360.65, 3.99, -247.30, 23.17, 7.98, 14.49},
    {219.30, 6.42, -295.57, 24.44, 12.85, 33.34},
    {453.61, 11.36, -189.07, 20.44, 22.72, 25.70},
    {323.19, 4.91, -431.41, 36.44, 9.81, 31.55},
    {-184.72, 30.08, -43.73, 19.72, 24.04, 11.56},
    {427.71, 35.41, 479.67, 25.66, 19.40, 19.74},
    {324.42, 4.18, 149.48, 31.15, 8.35, 16.69},
    {88.23, 10.57, -108.13, 37.00, 21.13, 33.30},
    {18.16, 8.47, -502.13, 18.83, 16.94, 31.05},
    {-397.68, 9.52, -322.93, 30.25, 19.04, 12.76},
    {130.03, 11.01, -512.01, 34.21, 22.03, 14.04},
    {562.59, 3.24, 574.73, 26.31, 6.47, 23.31},
    {371.83, 6.03, -195.98, 18.71, 12.05, 27.58},
    {375.99, 7.57, -230.49, 19.67, 15.13, 28.09},
    {93.83, 12.29, 181.43, 19.71, 24.58, 23.22},
    {110.09, 7.41, 438.73, 17.06, 14.83, 26.15},
    {122.64, 4.04, 257.63, 26.92, 8.09, 12.67},
    {-18.74, 11.35, 587.79, 25.35, 22.71, 10.66},
    {-106.00, 11.29, 291.31, 31.58, 22.57, 35.33},
    {-374.93, 3.67, 412.91, 32.46, 7.34, 16.82},
    {161.53, 6.49, 391.35, 22.05, 12.98, 13.12},
    {387.90, 7.52, 392.45, 16.02, 15.05, 17.41},
    {-322.69, 12.34, 57.01, 16.16, 24.68, 39.06},
    {217.06, 5.52, 285.29, 16.52, 11.04, 18.84},
    {435.89, 11.11, 143.86, 29.80, 22.23, 30.94},
    {593.43, 9.52, 30.93, 19.15, 19.04, 24.22},
    {-81.53, 5.25, 514.68, 15.55, 10.50, 35.70},
    {-380.57, 11.47, -152.16, 34.85, 22.94, 28.21},
    {-358.89, 31.63, -574.79, 12.82, 28.14, 12.80},
    {181.59, 6.33, -523.91, 26.57, 12.65, 37.93},
    {-56.12, 11.02, 57.28, 39.08, 22.04, 34.08},
    {-135.87, 3.84, -437.60, 26.21, 7.69, 16.66},
    {-467.90, 15.72, -251.73, 17.38, 8.87, 14.61},
    {201.21, 13.14, -419.70, 14.27, 26.28, 29.15},
    {568.33, 3.95, -235.04, 32.35, 7.91, 24.38},
    {86.46, 14.45, 210.02, 15.78, 28.89, 36.55},
    {-544.24, 6.40, 578.36, 33.20, 12.80, 14.74},
    {450.27, 5.61, -407.15, 36.01, 11.23, 20.23},
    {520.70, 5.95, -396.17, 10.37, 11.90, 22.21},
    {80.00, 10.00, 0.00, 15.00, 2.00, 15.00},
    {60.10, 13.00, 60.10, 15.00, 2.00, 15.00},
    {0.00, 16.00, 90.00, 15.00, 2.00, 15.00},
    {-67.18, 19.00, 67.18, 15.00, 2.00, 15.00},
    {-100.00, 22.00, 0.00, 15.00, 2.00, 15.00},
    {-74.25, 25.00, -74.25, 15.00, 2.00, 15.00},
    {-0.00, 28.00, -110.00, 15.00, 2.00, 15.00},
    {81.32, 31.00, -81.32, 15.00, 2.00, 15.00},
    {120.00, 34.00, -0.00, 15.00, 2.00, 15.00},
    {88.39, 37.00, 88.39, 15.00, 2.00, 15.00},
    {0.00, 40.00, 130.00, 15.00, 2.00, 15.00},
    {-95.46, 43.00, 95.46, 15.00, 2.00, 15.00},
    {-140.00, 46.00, 0.00, 15.00, 2.00, 15.00},
    {-102.53, 49.00, -102.53, 15.00, 2.00, 15.00},
    {-0.00, 52.00, -150.00, 15.00, 2.00, 15.00},
    {109.60, 55.00, -109.60, 15.00, 2.00, 15.00},
    {160.00, 58.00, -0.00, 15.00, 2.00, 15.00},
    {116.67, 61.00, 116.67, 15.00, 2.00, 15.00},
    {0.00, 64.00, 170.00, 15.00, 2.00, 15.00},
    {-123.74, 67.00, 123.74, 15.00, 2.00, 15.00}
};
static int map_count = sizeof(map_geo) / sizeof(Box);

float phys_rand_f() { return ((float)(rand()%1000)/500.0f) - 1.0f; }

static inline float angle_diff(float a, float b) {
    float d = a - b;
    while (d < -180) d += 360;
    while (d > 180) d -= 360;
    return d;
}

int check_hit_location(float ox, float oy, float oz, float dx, float dy, float dz, PlayerState *target) {
    if (!target->active) return 0;
    float tx = target->x; float tz = target->z;
    float h_size = target->in_vehicle ? 4.0f : HEAD_SIZE;
    float h_off = target->in_vehicle ? 2.0f : HEAD_OFFSET;
    float head_y = target->y + h_off;
    float vx = tx - ox, vy = head_y - oy, vz = tz - oz;
    float t = vx*dx + vy*dy + vz*dz;
    if (t > 0) {
        float cx = ox + dx*t, cy = oy + dy*t, cz = oz + dz*t;
        float dist_sq = (tx-cx)*(tx-cx) + (head_y-cy)*(head_y-cy) + (tz-cz)*(tz-cz);
        if (dist_sq < (h_size*h_size)) return 2;
    }
    float body_y = target->y + 2.0f;
    vx = tx - ox; vy = body_y - oy; vz = tz - oz;
    t = vx*dx + vy*dy + vz*dz;
    if (t > 0) {
        float cx = ox + dx*t, cy = oy + dy*t, cz = oz + dz*t;
        float dist_sq = (tx-cx)*(tx-cx) + (body_y-cy)*(body_y-cy) + (tz-cz)*(tz-cz);
        if (dist_sq < 7.2f) return 1; 
    }
    return 0;
}

void apply_friction(PlayerState *p) {
    float speed = sqrtf(p->vx*p->vx + p->vz*p->vz);
    if (speed < 0.001f) { p->vx = 0; p->vz = 0; return; }
    
    float drop = 0;
    if (p->in_vehicle) {
        drop = speed * BUGGY_FRICTION;
    } 
    else if (p->on_ground) {
        if (p->crouching) {
            if (speed > 0.75f) drop = speed * SLIDE_FRICTION;
            else drop = speed * (FRICTION * 3.0f); 
        } else {
            float control = (speed < STOP_SPEED) ? STOP_SPEED : speed;
            drop = control * FRICTION; 
        }
    }
    float newspeed = speed - drop;
    if (newspeed < 0) newspeed = 0;
    newspeed /= speed;
    p->vx *= newspeed; p->vz *= newspeed;
}

void accelerate(PlayerState *p, float wish_x, float wish_z, float wish_speed, float accel) {
    if (p->in_vehicle) {
        float current_speed = (p->vx * wish_x) + (p->vz * wish_z);
        float add_speed = wish_speed - current_speed;
        if (add_speed <= 0) return;
        float acc_speed = accel * BUGGY_MAX_SPEED;
        if (acc_speed > add_speed) acc_speed = add_speed;
        p->vx += acc_speed * wish_x; p->vz += acc_speed * wish_z;
        return;
    }
    float speed = sqrtf(p->vx*p->vx + p->vz*p->vz);
    if (p->crouching && speed > 0.75f && p->on_ground) return;
    if (p->crouching && p->on_ground && speed < 0.75f && wish_speed > CROUCH_SPEED) wish_speed = CROUCH_SPEED;
    float current_speed = (p->vx * wish_x) + (p->vz * wish_z);
    float add_speed = wish_speed - current_speed;
    if (add_speed <= 0) return;
    float acc_speed = accel * MAX_SPEED; 
    if (acc_speed > add_speed) acc_speed = add_speed;
    p->vx += acc_speed * wish_x; p->vz += acc_speed * wish_z;
}

void resolve_collision(PlayerState *p) {
    float pw = p->in_vehicle ? 3.0f : PLAYER_WIDTH;
    float ph = p->in_vehicle ? 3.0f : (p->crouching ? (PLAYER_HEIGHT / 2.0f) : PLAYER_HEIGHT);
    p->on_ground = 0;
    if (p->y < 0) { p->y = 0; p->vy = 0; p->on_ground = 1; }
    for(int i=1; i<map_count; i++) {
        Box b = map_geo[i];
        if (p->x + pw > b.x - b.w/2 && p->x - pw < b.x + b.w/2 &&
            p->z + pw > b.z - b.d/2 && p->z - pw < b.z + b.d/2) {
            if (p->y < b.y + b.h/2 && p->y + ph > b.y - b.h/2) {
                float prev_y = p->y - p->vy;
                if (prev_y >= b.y + b.h/2) {
                    p->y = b.y + b.h/2; p->vy = 0; p->on_ground = 1;
                } else {
                    float dx = p->x - b.x; float dz = p->z - b.z;
                    float w = (b.w > 0.1f) ? b.w : 1.0f;
                    float d = (b.d > 0.1f) ? b.d : 1.0f;
                    if (fabs(dx)/w > fabs(dz)/d) { 
                        p->vx = 0; p->x = (dx > 0) ? b.x + b.w/2 + pw : b.x - b.w/2 - pw;
                    } else { 
                        p->vz = 0; p->z = (dz > 0) ? b.z + b.d/2 + pw : b.z - b.d/2 - pw;
                    }
                }
            }
        }
    }
}

void phys_respawn(PlayerState *p, unsigned int now) {
    p->active = 1; p->state = STATE_ALIVE;
    p->health = 100; p->shield = 100; p->respawn_time = 0; p->in_vehicle = 0;
    if (rand()%2 == 0) { p->x = 0; p->z = 0; p->y = 80; } 
    else { float ang = phys_rand_f() * 6.28f;
        p->x = sinf(ang) * 500; p->z = cosf(ang) * 500; p->y = 20;
    }
    p->current_weapon = WPN_MAGNUM;
    for(int i=0; i<MAX_WEAPONS; i++) p->ammo[i] = WPN_STATS[i].ammo_max;
    if (p->is_bot) {
        PlayerState *winner = get_best_bot();
        if (winner && winner != p) evolve_bot(p, winner);
    }
}

void update_weapons(PlayerState *p, PlayerState *targets, int shoot, int reload) {
    if (p->in_vehicle) return; 
    if (p->reload_timer > 0) p->reload_timer--;
    if (p->attack_cooldown > 0) p->attack_cooldown--;
    if (p->is_shooting > 0) p->is_shooting--;

    int w = p->current_weapon;
    if (reload && p->reload_timer == 0 && w != WPN_KNIFE) {
        if (p->ammo[w] < WPN_STATS[w].ammo_max) {
            if (p->ammo[w] > 0) p->reload_timer = RELOAD_TIME_TACTICAL;
            else p->reload_timer = RELOAD_TIME_FULL; 
        }
    }
    if (p->reload_timer == 1) p->ammo[w] = WPN_STATS[w].ammo_max;
    if (shoot && p->attack_cooldown == 0 && p->reload_timer == 0) {
        if (w != WPN_KNIFE && p->ammo[w] <= 0) p->reload_timer = RELOAD_TIME_FULL;
        else {
            p->is_shooting = 5; p->recoil_anim = 1.0f;
            p->attack_cooldown = WPN_STATS[w].rof;
            if (w != WPN_KNIFE) p->ammo[w]--;
            
            float r = -p->yaw * 0.0174533f; float rp = p->pitch * 0.0174533f;
            float dx = sinf(r) * cosf(rp); float dy = sinf(rp); float dz = -cosf(r) * cosf(rp);
            if (WPN_STATS[w].spr > 0) {
                dx += phys_rand_f() * WPN_STATS[w].spr;
                dy += phys_rand_f() * WPN_STATS[w].spr;
                dz += phys_rand_f() * WPN_STATS[w].spr;
            }

            for(int i=0; i<MAX_CLIENTS; i++) {
                if (p == &targets[i]) continue;
                if (!targets[i].active) continue;
                if (w == WPN_KNIFE) {
                    float kx = p->x - targets[i].x;
                    float ky = p->y - targets[i].y; float kz = p->z - targets[i].z;
                    if ((kx*kx + ky*ky + kz*kz) > MELEE_RANGE_SQ + 22.0f ) continue;
                }
                int hit_type = check_hit_location(p->x, p->y + EYE_HEIGHT, p->z, dx, dy, dz, &targets[i]);
                if (hit_type > 0) {
                    printf("🔫 HIT! Dmg: %d on Target %d\n", WPN_STATS[w].dmg, i);
                    int damage = WPN_STATS[w].dmg;
                    p->accumulated_reward += 10.0f;
                    targets[i].shield_regen_timer = SHIELD_REGEN_DELAY;
                    if (hit_type == 2 && targets[i].shield <= 0) { damage *= 3; p->hit_feedback = 20;
                    } else { p->hit_feedback = 10; } 
                    
                    if (targets[i].shield > 0) {
                        if (targets[i].shield >= damage) { targets[i].shield -= damage; damage = 0; } 
                        else { damage -= targets[i].shield; targets[i].shield = 0; }
                    }
                    targets[i].health -= damage;
                    if(targets[i].health <= 0) {
                        p->kills++; targets[i].deaths++; 
                        p->accumulated_reward += 1000.0f;
                        p->hit_feedback = 30; // KILL CONFIRM (Triggers Double Ring)
                        phys_respawn(&targets[i], 0);
                    }
                }
            }
        }
    }
}

void phys_store_history(ServerState *server, int client_id, unsigned int now) {
    if (client_id < 0 || client_id >= MAX_CLIENTS) return;
    int slot = (now / 16) % LAG_HISTORY; 
    server->history[client_id][slot].active = 1;
    server->history[client_id][slot].timestamp = now;
    server->history[client_id][slot].x = server->players[client_id].x;
    server->history[client_id][slot].y = server->players[client_id].y;
    server->history[client_id][slot].z = server->players[client_id].z;
}

int phys_resolve_rewind(ServerState *server, int client_id, unsigned int target_time, float *out_pos) {
    LagRecord *hist = server->history[client_id];
    for(int i=0; i<LAG_HISTORY; i++) {
        if (!hist[i].active) continue;
        if (hist[i].timestamp == target_time) { 
            out_pos[0] = hist[i].x; out_pos[1] = hist[i].y; out_pos[2] = hist[i].z;
            return 1;
        }
    }
    return 0;
}
#endif
--- FILE END: packages/common/physics.h ---
--- FILE START: packages/simulation/local_game.h ---
#ifndef LOCAL_GAME_H
#define LOCAL_GAME_H

#include "../common/protocol.h"
#include "../common/physics.h"
#include <string.h>

ServerState local_state;
int was_holding_jump = 0;

void local_update(float fwd, float str, float yaw, float pitch, int shoot, int weapon_req, int jump, int crouch, int reload, void *server_context, unsigned int cmd_time);
void update_entity(PlayerState *p, float dt, void *server_context, unsigned int cmd_time);
void local_init_match(int num_players, int mode);

float rand_weight() { return ((float)(rand()%2000)/1000.0f) - 1.0f; } 
float rand_pos() { return ((float)(rand()%1000)/1000.0f); } 

void init_genome(BotGenome *g) {
    g->version = 1;
    g->w_aggro = 0.5f + rand_weight() * 0.5f;
    g->w_strafe = rand_weight();
    g->w_jump = 0.05f + rand_pos() * 0.1f; 
    g->w_slide = 0.01f + rand_pos() * 0.05f;
    g->w_turret = 5.0f + rand_pos() * 10.0f;
    g->w_repel = 1.0f + rand_pos();
}

void evolve_bot(PlayerState *loser, PlayerState *winner) {
    loser->brain = winner->brain;
    loser->brain.w_aggro += rand_weight() * 0.1f;
    loser->brain.w_strafe += rand_weight() * 0.1f;
    loser->brain.w_jump += rand_weight() * 0.01f;
    loser->brain.w_slide += rand_weight() * 0.01f;
}

PlayerState* get_best_bot() {
    PlayerState *best = NULL;
    float max_score = -99999.0f;
    for(int i=1; i<MAX_CLIENTS; i++) {
        if (!local_state.players[i].active) continue;
        if (local_state.players[i].accumulated_reward > max_score) {
            max_score = local_state.players[i].accumulated_reward;
            best = &local_state.players[i];
        }
    }
    return best;
}

// --- BOT AI ---
void bot_think(int bot_idx, PlayerState *players, float *out_fwd, float *out_yaw, int *out_buttons) {
    PlayerState *me = &players[bot_idx];
    if (me->state == STATE_DEAD) { *out_buttons = 0; return; }

    int target_idx = -1;
    float min_dist = 9999.0f;

    for (int i = 0; i < MAX_CLIENTS; i++) {
        if (i == bot_idx) continue;
        if (!players[i].active) continue;
        if (players[i].state == STATE_DEAD) continue;
        
        float dx = players[i].x - me->x;
        float dz = players[i].z - me->z;
        float dist = sqrtf(dx*dx + dz*dz);
        
        if (i == 0 || dist < min_dist) { 
            if (i == 0) dist *= 0.5f;
            if (dist < min_dist) { min_dist = dist; target_idx = i; }
        }
    }

    if (target_idx != -1) {
        PlayerState *t = &players[target_idx];
        float dx = t->x - me->x;
        float dz = t->z - me->z;
        float target_yaw = atan2f(dx, dz) * (180.0f / 3.14159f);
        
        float turn_speed = (me->brain.w_turret > 1.0f) ? me->brain.w_turret : 10.0f;
        float diff = angle_diff(target_yaw, *out_yaw);
        if (diff > turn_speed) diff = turn_speed;
        if (diff < -turn_speed) diff = -turn_speed;
        *out_yaw += diff;
        
        *out_buttons |= BTN_ATTACK;
        
        if (min_dist > 15.0f) *out_fwd = me->brain.w_aggro;
        else if (min_dist < 5.0f) *out_fwd = -me->brain.w_aggro; 
        else *out_fwd = 0.2f; 
        
        *out_yaw += me->brain.w_strafe * 10.0f;
        if (me->on_ground && (rand()%1000 < (me->brain.w_jump * 1000.0f))) *out_buttons |= BTN_JUMP;
        if (me->on_ground && (rand()%1000 < (me->brain.w_slide * 1000.0f))) *out_buttons |= BTN_CROUCH;
        if (me->ammo[me->current_weapon] <= 0) *out_buttons |= BTN_RELOAD;
    } else {
        *out_yaw += 2.0f;
        *out_fwd = 0.5f;
    }
}

// --- UPDATE LOOP ---
void update_entity(PlayerState *p, float dt, void *server_context, unsigned int cmd_time) {
    if (!p->active) return;
    if (p->state == STATE_DEAD) return;

    apply_friction(p);
    float g = (p->in_jump) ? GRAVITY_FLOAT : GRAVITY_DROP;
    p->vy -= g; 
    p->y += p->vy;
    
    resolve_collision(p);
    p->x += p->vx;
    p->z += p->vz;

    if (p->recoil_anim > 0) p->recoil_anim -= 0.1f;
    if (p->recoil_anim < 0) p->recoil_anim = 0;
    if (p->hit_feedback > 0) p->hit_feedback--;

    update_weapons(p, local_state.players, p->in_shoot > 0, p->in_reload > 0);
}

void local_update(float fwd, float str, float yaw, float pitch, int shoot, int weapon_req, int jump, int crouch, int reload, void *server_context, unsigned int cmd_time) {
    PlayerState *p0 = &local_state.players[0];
    p0->yaw = yaw; p0->pitch = pitch;
    if (weapon_req >= 0 && weapon_req < MAX_WEAPONS) p0->current_weapon = weapon_req;
    float rad = yaw * 3.14159f / 180.0f;
    float wish_x = sinf(rad) * fwd + cosf(rad) * str;
    float wish_z = cosf(rad) * fwd - sinf(rad) * str;
    
    float wish_speed = sqrtf(wish_x*wish_x + wish_z*wish_z);
    if (wish_speed > 1.0f) { wish_speed = 1.0f; wish_x/=wish_speed; wish_z/=wish_speed; }
    wish_speed *= MAX_SPEED;
    accelerate(p0, wish_x, wish_z, wish_speed, ACCEL);
    
    int fresh_jump_press = (jump && !was_holding_jump);
    // --- PHASE 485: TUNED SLIDE JUMP ---
    if (jump && p0->on_ground) {
        float speed = sqrtf(p0->vx*p0->vx + p0->vz*p0->vz);
        if (p0->crouching && speed > 0.5f && fresh_jump_press) {
            float boost_mult = 1.0f + (0.25f / speed);
            if (boost_mult > 1.4f) boost_mult = 1.4f;
            if (boost_mult < 1.02f) boost_mult = 1.02f;
            p0->vx *= boost_mult;
            p0->vz *= boost_mult;
        }
        p0->y += 0.1f;
        p0->vy += JUMP_FORCE;
    }
    p0->in_shoot = shoot; p0->in_reload = reload; p0->crouching = crouch;
    p0->in_jump = jump; 
    was_holding_jump = jump;
    
    for(int i=0; i<MAX_CLIENTS; i++) {
        PlayerState *p = &local_state.players[i];
        if (!p->active) continue;
        if (i > 0 && p->active && p->state != STATE_DEAD) {
            float b_fwd=0, b_yaw=p->yaw;
            int b_btns=0;
            bot_think(i, local_state.players, &b_fwd, &b_yaw, &b_btns);
            p->yaw = b_yaw;
            float brad = b_yaw * 3.14159f / 180.0f;
            float bx = sinf(brad) * b_fwd;
            float bz = cosf(brad) * b_fwd;
            accelerate(p, bx, bz, MAX_SPEED, ACCEL);
            p->in_shoot = (b_btns & BTN_ATTACK);
            p->in_jump = (b_btns & BTN_JUMP);
            p->in_reload = (b_btns & BTN_RELOAD);
            p->crouching = (b_btns & BTN_CROUCH);
            if ((b_btns & BTN_JUMP) && p->on_ground) { p->y += 0.1f; p->vy += JUMP_FORCE; }
        }
        update_entity(p, 0.016f, server_context, cmd_time);
    }
}

void local_init_match(int num_players, int mode) {
    memset(&local_state, 0, sizeof(ServerState));
    local_state.game_mode = mode;
    local_state.players[0].active = 1;
    phys_respawn(&local_state.players[0], 0);
    for(int i=1; i<num_players; i++) {
        local_state.players[i].active = 1;
        phys_respawn(&local_state.players[i], i*100);
        init_genome(&local_state.players[i].brain);
    }
}
#endif
--- FILE END: packages/simulation/local_game.h ---
--- FILE START: apps/lobby/src/main.c ---
#define SDL_MAIN_HANDLED
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>

#ifdef _WIN32
    #include <winsock2.h>
    #include <ws2tcpip.h>
    #pragma comment(lib, "ws2_32.lib")
#else
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    #include <unistd.h>
    #include <fcntl.h>
    #include <netdb.h>
#endif

#include <SDL2/SDL.h>
#include <SDL2/SDL_opengl.h>
#include <GL/glu.h>

#include "../../../packages/common/protocol.h"
#include "../../../packages/common/physics.h"
#include "../../../packages/simulation/local_game.h"

#define STATE_LOBBY 0
#define STATE_GAME_NET 1
#define STATE_GAME_LOCAL 2
#define STATE_LISTEN_SERVER 99

char SERVER_HOST[64] = "s.farthq.com";
int SERVER_PORT = 6969;

int app_state = STATE_LOBBY;
int wpn_req = 1; 
int my_client_id = -1;

float cam_yaw = 0.0f;
float cam_pitch = 0.0f;
float current_fov = 75.0f;

#define Z_FAR 8000.0f

int sock = -1;
struct sockaddr_in server_addr;

void draw_char(char c, float x, float y, float s) {
    glLineWidth(2.0f); glBegin(GL_LINES); // Thicker text for Cyberpunk feel
    if(c>='0'&&c<='9'){ glVertex2f(x,y+s);glVertex2f(x+s,y+s);glVertex2f(x+s,y);glVertex2f(x,y);glVertex2f(x,y+s); }
    else if(c=='A'){glVertex2f(x,y);glVertex2f(x,y+s/2);glVertex2f(x,y+s/2);glVertex2f(x+s,y+s/2);glVertex2f(x+s,y+s/2);glVertex2f(x+s,y);glVertex2f(x,y+s/2);glVertex2f(x+s/2,y+s);glVertex2f(x+s/2,y+s);glVertex2f(x+s,y+s/2);}
    else if(c=='B'){glVertex2f(x,y);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x+s*0.8,y+s);glVertex2f(x+s*0.8,y+s);glVertex2f(x+s,y+s*0.75);glVertex2f(x+s,y+s*0.75);glVertex2f(x+s*0.8,y+s/2);glVertex2f(x+s*0.8,y+s/2);glVertex2f(x,y+s/2);glVertex2f(x,y+s/2);glVertex2f(x+s*0.8,y+s/2);glVertex2f(x+s*0.8,y+s/2);glVertex2f(x+s,y+s/4);glVertex2f(x+s,y+s/4);glVertex2f(x+s*0.8,y);glVertex2f(x+s*0.8,y);glVertex2f(x,y);}
    else if(c=='D'){glVertex2f(x,y);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x+s*0.8,y+s);glVertex2f(x+s*0.8,y+s);glVertex2f(x+s,y+s/2);glVertex2f(x+s,y+s/2);glVertex2f(x+s*0.8,y+s);glVertex2f(x+s*0.8,y+s);glVertex2f(x,y);}
    else if(c=='J'){glVertex2f(x+s,y+s);glVertex2f(x+s,y);glVertex2f(x+s,y);glVertex2f(x,y);glVertex2f(x,y);glVertex2f(x,y+s/2);}
    else if(c=='O'){glVertex2f(x,y);glVertex2f(x+s,y);glVertex2f(x+s,y);glVertex2f(x+s,y+s);glVertex2f(x+s,y+s);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x,y);}
    else if(c=='I'){glVertex2f(x+s/2,y);glVertex2f(x+s/2,y+s);glVertex2f(x,y);glVertex2f(x+s,y);glVertex2f(x,y+s);glVertex2f(x+s,y+s);}
    else if(c=='N'){glVertex2f(x,y);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x+s,y);glVertex2f(x+s,y);glVertex2f(x+s,y+s);}
    else if(c=='S'){glVertex2f(x+s,y+s);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x,y+s/2);glVertex2f(x,y+s/2);glVertex2f(x+s,y+s/2);glVertex2f(x+s,y+s/2);glVertex2f(x+s,y);glVertex2f(x+s,y);glVertex2f(x,y);}
    else if(c=='E'){glVertex2f(x+s,y);glVertex2f(x,y);glVertex2f(x,y);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x+s,y+s);glVertex2f(x,y+s/2);glVertex2f(x+s*0.8,y+s/2);}
    else if(c=='R'){glVertex2f(x,y);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x+s,y+s);glVertex2f(x+s,y+s);glVertex2f(x+s,y+s/2);glVertex2f(x+s,y+s/2);glVertex2f(x,y+s/2);glVertex2f(x,y+s/2);glVertex2f(x+s,y);}
    else if(c=='V'){glVertex2f(x,y+s);glVertex2f(x+s/2,y);glVertex2f(x+s/2,y);glVertex2f(x+s,y+s);}
    else if(c==' '){} 
    else { glVertex2f(x,y);glVertex2f(x+s,y);glVertex2f(x+s,y);glVertex2f(x+s,y+s);glVertex2f(x+s,y+s);glVertex2f(x,y+s);glVertex2f(x,y+s);glVertex2f(x,y); }
    glEnd();
}
void draw_string(const char* str, float x, float y, float size) { while(*str) { draw_char(*str, x, y, size); x += size * 1.5f; str++; } }

#define MAX_TRAILS 4096 
#define GRID_SIZE 50.0f
typedef struct { int cx, cz; float life; } Trail;
Trail trails[MAX_TRAILS];
int trail_head = 0;

void add_trail(int x, int z) {
    int prev = (trail_head - 1 + MAX_TRAILS) % MAX_TRAILS;
    if (trails[prev].cx == x && trails[prev].cz == z && trails[prev].life > 0.9f) return;
    trails[trail_head].cx = x; trails[trail_head].cz = z;
    trails[trail_head].life = 1.0f;
    trail_head = (trail_head + 1) % MAX_TRAILS;
}

void update_and_draw_trails() {
    glEnable(GL_BLEND); glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
    for(int i=0; i<MAX_CLIENTS; i++) {
        PlayerState *p = &local_state.players[i];
        if (p->active && p->on_ground) {
            int gx = (int)floorf(p->x / GRID_SIZE) * (int)GRID_SIZE + (int)(GRID_SIZE/2);
            int gz = (int)floorf(p->z / GRID_SIZE) * (int)GRID_SIZE + (int)(GRID_SIZE/2);
            add_trail(gx, gz);
        }
    }
    glLineWidth(2.0f);
    for(int i=0; i<MAX_TRAILS; i++) {
        if (trails[i].life > 0) {
            float s = (GRID_SIZE / 2.0f) - 4.0f;
            // Trails are now HOT PINK
            glColor4f(1.0f, 0.0f, 0.8f, trails[i].life); 
            glBegin(GL_LINE_LOOP);
            glVertex3f(trails[i].cx - s, 0.2f, trails[i].cz - s);
            glVertex3f(trails[i].cx + s, 0.2f, trails[i].cz - s);
            glVertex3f(trails[i].cx + s, 0.2f, trails[i].cz + s);
            glVertex3f(trails[i].cx - s, 0.2f, trails[i].cz + s);
            glEnd();
            trails[i].life -= 0.02f;
        }
    }
    glDisable(GL_BLEND);
}

void draw_grid() {
    glLineWidth(1.0f); glBegin(GL_LINES); 
    // THE MATRIX FLOOR (Cyan)
    glColor3f(0.0f, 1.0f, 1.0f); 
    for(int i=-4000; i<=4000; i+=50) { 
        glVertex3f(i, 0.1f, -4000); glVertex3f(i, 0.1f, 4000);
        glVertex3f(-4000, 0.1f, i); glVertex3f(4000, 0.1f, i); 
    }
    glEnd();
}

// --- NEON BRUTALIST BLOCK RENDERER ---
void draw_map() {
    // Enable blending for that glassy look if we wanted, but solid matte is cleaner for now
    // glDisable(GL_BLEND);
    
    for(int i=1; i<map_count; i++) {
        Box b = map_geo[i];
        
        // 1. PROCEDURAL NEON COLOR
        // Generate a color based on world position. 
        // This creates gradients across the city.
        float nr = 0.5f + 0.5f * sinf(b.x * 0.005f + b.y * 0.01f);
        float ng = 0.5f + 0.5f * sinf(b.z * 0.005f + 2.0f);
        float nb = 0.5f + 0.5f * sinf(b.x * 0.005f + 4.0f);
        
        // Boost brightness for the "Neon" effect
        if(nr > 0.8f) nr = 1.0f;
        if(ng > 0.8f) ng = 1.0f;
        if(nb > 0.8f) nb = 1.0f;

        glPushMatrix(); 
        glTranslatef(b.x, b.y, b.z); 
        glScalef(b.w, b.h, b.d);
        
        // 2. THE SOLID CORE (Deep Matte Black)
        // We render the faces dark so the edges pop.
        glBegin(GL_QUADS); 
        glColor3f(0.02f, 0.02f, 0.02f); // Almost black
        
        // Top
        glVertex3f(-0.5,0.5,0.5); glVertex3f(0.5,0.5,0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(-0.5,0.5,-0.5);
        // Bottom
        glVertex3f(-0.5,-0.5,0.5); glVertex3f(0.5,-0.5,0.5); glVertex3f(0.5,-0.5,-0.5); glVertex3f(-0.5,-0.5,-0.5);
        // Front
        glVertex3f(-0.5,-0.5,0.5); glVertex3f(0.5,-0.5,0.5); glVertex3f(0.5,0.5,0.5); glVertex3f(-0.5,0.5,0.5);
        // Back
        glVertex3f(-0.5,-0.5,-0.5); glVertex3f(0.5,-0.5,-0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(-0.5,0.5,-0.5);
        // Left
        glVertex3f(-0.5,-0.5,-0.5); glVertex3f(-0.5,-0.5,0.5); glVertex3f(-0.5,0.5,0.5); glVertex3f(-0.5,0.5,-0.5);
        // Right
        glVertex3f(0.5,-0.5,0.5); glVertex3f(0.5,-0.5,-0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(0.5,0.5,0.5);
        glEnd();
        
        // 3. THE NEON CAGE (Wireframe)
        glLineWidth(2.0f); 
        glColor3f(nr, ng, nb); 
        
        // Using LINE_LOOP for top/bottom and LINES for pillars is efficient enough
        // Top Loop
        glBegin(GL_LINE_LOOP);
        glVertex3f(-0.5, 0.5, 0.5); glVertex3f(0.5, 0.5, 0.5); glVertex3f(0.5, 0.5, -0.5); glVertex3f(-0.5, 0.5, -0.5);
        glEnd();
        
        // Bottom Loop
        glBegin(GL_LINE_LOOP);
        glVertex3f(-0.5, -0.5, 0.5); glVertex3f(0.5, -0.5, 0.5); glVertex3f(0.5, -0.5, -0.5); glVertex3f(-0.5, -0.5, -0.5);
        glEnd();
        
        // Vertical Pillars
        glBegin(GL_LINES);
        glVertex3f(-0.5, -0.5, 0.5); glVertex3f(-0.5, 0.5, 0.5);
        glVertex3f(0.5, -0.5, 0.5); glVertex3f(0.5, 0.5, 0.5);
        glVertex3f(0.5, -0.5, -0.5); glVertex3f(0.5, 0.5, -0.5);
        glVertex3f(-0.5, -0.5, -0.5); glVertex3f(-0.5, 0.5, -0.5);
        glEnd();

        glPopMatrix();
    }
}

void draw_buggy_model() {
    // Chassis - Cyber Grey
    glColor3f(0.2f, 0.2f, 0.2f);
    glPushMatrix(); glScalef(2.0f, 1.0f, 3.5f); 
    glBegin(GL_QUADS); 
    glVertex3f(-1,1,1); glVertex3f(1,1,1); glVertex3f(1,1,-1); glVertex3f(-1,1,-1); 
    glVertex3f(-1,-1,1); glVertex3f(1,-1,1); glVertex3f(1,1,1); glVertex3f(-1,1,1); 
    glVertex3f(-1,-1,-1);
    glVertex3f(-1,1,-1); glVertex3f(1,1,-1); glVertex3f(1,-1,-1); 
    glVertex3f(1,-1,-1); glVertex3f(1,1,-1); glVertex3f(1,1,1); glVertex3f(1,-1,1); 
    glVertex3f(-1,-1,1); glVertex3f(-1,1,1); glVertex3f(-1,1,-1); glVertex3f(-1,-1,-1); 
    glEnd(); 
    
    // Neon Trim for Buggy
    glLineWidth(2.0f); glColor3f(1.0f, 0.0f, 0.0f); // Red Trim
    glBegin(GL_LINES);
    glVertex3f(-1,1,1); glVertex3f(1,1,1);
    glVertex3f(1,1,1); glVertex3f(1,1,-1);
    glVertex3f(1,1,-1); glVertex3f(-1,1,-1);
    glVertex3f(-1,1,-1); glVertex3f(-1,1,1);
    glEnd();
    
    glPopMatrix();
    
    // Wheels - Neon Blue Rims
    glColor3f(0.1f, 0.1f, 0.1f);
    float wx[] = {-2.2, 2.2, -2.2, 2.2};
    float wz[] = {2.5, 2.5, -2.5, -2.5};
    for(int i=0; i<4; i++) {
        glPushMatrix();
        glTranslatef(wx[i], -0.5f, wz[i]); glScalef(0.8f, 1.5f, 1.5f);
        glBegin(GL_QUADS); 
        glColor3f(0.1f, 0.1f, 0.1f); // Tire
        glVertex3f(-0.5,0.5,0.5); glVertex3f(0.5,0.5,0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(-0.5,0.5,-0.5);
        glVertex3f(-0.5,-0.5,0.5); glVertex3f(0.5,-0.5,0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(-0.5,0.5,-0.5);
        glVertex3f(-0.5,-0.5,-0.5); glVertex3f(-0.5,0.5,-0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(0.5,-0.5,-0.5);
        glVertex3f(0.5,-0.5,-0.5);
        glVertex3f(0.5,0.5,-0.5); glVertex3f(0.5,0.5,0.5); glVertex3f(0.5,-0.5,0.5);
        glVertex3f(-0.5,-0.5,0.5); glVertex3f(-0.5,0.5,0.5); glVertex3f(-0.5,0.5,-0.5); glVertex3f(-0.5,-0.5,-0.5);
        glVertex3f(0.5,0.5,0.5); glVertex3f(0.5,-0.5,0.5); glVertex3f(-0.5,-0.5,0.5); glVertex3f(-0.5,0.5,0.5);
        glEnd(); 
        
        // Rim Line
        glLineWidth(2.0f); glColor3f(0.0f, 1.0f, 1.0f); 
        glBegin(GL_LINE_LOOP);
        glVertex3f(-0.51, 0.5, 0.5); glVertex3f(-0.51, -0.5, 0.5); glVertex3f(-0.51, -0.5, -0.5); glVertex3f(-0.51, 0.5, -0.5);
        glEnd();
        
        glPopMatrix();
    }
}

void draw_gun_model(int weapon_id) {
    switch(weapon_id) {
        case WPN_KNIFE:   glColor3f(0.8f, 0.8f, 0.9f); glScalef(0.05f, 0.05f, 0.8f); break;
        case WPN_MAGNUM:  glColor3f(0.4f, 0.4f, 0.4f); glScalef(0.15f, 0.2f, 0.5f); break;
        case WPN_AR:      glColor3f(0.2f, 0.3f, 0.2f); glScalef(0.1f, 0.15f, 1.2f); break;
        case WPN_SHOTGUN: glColor3f(0.5f, 0.3f, 0.2f); glScalef(0.25f, 0.15f, 0.8f); break;
        case WPN_SNIPER:  glColor3f(0.1f, 0.1f, 0.15f); glScalef(0.08f, 0.12f, 2.0f); break;
    }
    glBegin(GL_QUADS); 
    glVertex3f(-1,1,1);
    glVertex3f(1,1,1); glVertex3f(1,1,-1); glVertex3f(-1,1,-1); 
    glVertex3f(-1,-1,1); glVertex3f(1,-1,1); glVertex3f(1,1,1); glVertex3f(-1,1,1); 
    glVertex3f(-1,-1,-1); glVertex3f(-1,1,-1); glVertex3f(1,1,-1); glVertex3f(1,-1,-1); 
    glVertex3f(1,-1,-1); glVertex3f(1,1,-1); glVertex3f(1,1,1); glVertex3f(1,-1,1); 
    glVertex3f(-1,-1,1); glVertex3f(-1,1,1); glVertex3f(-1,1,-1); glVertex3f(-1,-1,-1); 
    glEnd();
    
    // Wireframe Gun
    glLineWidth(1.0f); glColor3f(1.0f, 1.0f, 1.0f);
    glBegin(GL_LINES);
    glVertex3f(-1,1,1); glVertex3f(1,1,1);
    glVertex3f(1,1,1); glVertex3f(1,1,-1);
    glVertex3f(-1,1,1); glVertex3f(-1,-1,1);
    glEnd();
}

void draw_weapon_p(PlayerState *p) {
    if (p->in_vehicle) return; 
    glPushMatrix();
    glLoadIdentity();
    float kick = p->recoil_anim * 0.2f;
    float reload_dip = (p->reload_timer > 0) ? sinf(p->reload_timer * 0.2f) * 0.5f - 0.5f : 0.0f;
    float speed = sqrtf(p->vx*p->vx + p->vz*p->vz);
    float bob = sinf(SDL_GetTicks() * 0.015f) * speed * 0.15f; 
    float x_offset = (current_fov < 50.0f) ? 0.25f : 0.4f;
    glTranslatef(x_offset, -0.5f + kick + reload_dip + (bob * 0.5f), -1.2f + (kick * 0.5f) + bob);
    glRotatef(-p->recoil_anim * 10.0f, 1, 0, 0);
    draw_gun_model(p->current_weapon);
    glPopMatrix();
}

void draw_head(int weapon_id) {
    switch(weapon_id) {
        case WPN_KNIFE:   glColor3f(0.8f, 0.8f, 0.9f); break;
        case WPN_MAGNUM:  glColor3f(0.4f, 0.4f, 0.4f); break;
        case WPN_AR:      glColor3f(0.2f, 0.3f, 0.2f); break;
        case WPN_SHOTGUN: glColor3f(0.5f, 0.3f, 0.2f); break;
        case WPN_SNIPER:  glColor3f(0.1f, 0.1f, 0.15f); break;
    }
    glBegin(GL_QUADS);
    glVertex3f(-0.4, 0.8, 0.4); glVertex3f(0.4, 0.8, 0.4); glVertex3f(0.4, 0, 0.4); glVertex3f(-0.4, 0, 0.4);
    glVertex3f(-0.4, 0.8, -0.4); glVertex3f(0.4, 0.8, -0.4);
    glVertex3f(0.4, 0, -0.4); glVertex3f(-0.4, 0, -0.4);
    glVertex3f(-0.4, 0.8, 0.4); glVertex3f(0.4, 0.8, 0.4); glVertex3f(0.4, 0.8, -0.4); glVertex3f(-0.4, 0.8, -0.4);
    glVertex3f(-0.4, 0, 0.4); glVertex3f(0.4, 0, 0.4); glVertex3f(0.4, 0, -0.4); glVertex3f(-0.4, 0, -0.4);
    glVertex3f(-0.4, 0.8, 0.4); glVertex3f(-0.4, 0, 0.4);
    glVertex3f(-0.4, 0, -0.4); glVertex3f(-0.4, 0.8, -0.4);
    glVertex3f(0.4, 0.8, 0.4); glVertex3f(0.4, 0, 0.4); glVertex3f(0.4, 0, -0.4); glVertex3f(0.4, 0.8, -0.4);
    glEnd();
}

void draw_player_3rd(PlayerState *p) {
    glPushMatrix();
    glTranslatef(p->x, p->y + 2.0f, p->z);
    glRotatef(-p->yaw, 0, 1, 0);
    if (p->in_vehicle) {
        draw_buggy_model();
    } else {
        if(p->health <= 0) glColor3f(0.2, 0, 0); else glColor3f(1, 0, 0);
        glPushMatrix(); glScalef(0.97f, 2.91f, 0.97f); 
        glBegin(GL_QUADS);
        glVertex3f(-0.5,-0.5,0.5); glVertex3f(0.5,-0.5,0.5); glVertex3f(0.5,0.5,0.5); glVertex3f(-0.5,0.5,0.5);
        glVertex3f(-0.5,0.5,0.5); glVertex3f(0.5,0.5,0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(-0.5,0.5,-0.5);
        glVertex3f(-0.5,-0.5,-0.5); glVertex3f(0.5,-0.5,-0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(-0.5,0.5,-0.5);
        glVertex3f(-0.5,-0.5,-0.5); glVertex3f(-0.5,-0.5,0.5); glVertex3f(-0.5,0.5,0.5);
        glVertex3f(-0.5,0.5,-0.5);
        glVertex3f(0.5,-0.5,0.5); glVertex3f(0.5,-0.5,-0.5); glVertex3f(0.5,0.5,-0.5); glVertex3f(0.5,0.5,0.5);
        glEnd(); glPopMatrix();
        glPushMatrix(); glTranslatef(0, 1.54f, 0); draw_head(p->current_weapon); glPopMatrix();
        glPushMatrix(); glTranslatef(0.5f, 1.0f, 0.5f);
        glRotatef(p->pitch, 1, 0, 0);   
        glScalef(0.8f, 0.8f, 0.8f); draw_gun_model(p->current_weapon); glPopMatrix(); 
    }
    glPopMatrix();
}

// --- NEW HELPER: Wireframe Circle ---
void draw_circle(float x, float y, float r, int segments) {
    glBegin(GL_LINE_LOOP);
    for(int i=0; i<segments; i++) {
        float theta = 2.0f * 3.1415926f * (float)i / (float)segments;
        float cx = r * cosf(theta);
        float cy = r * sinf(theta);
        glVertex2f(x + cx, y + cy);
    }
    glEnd();
}

void draw_hud(PlayerState *p) {
    glDisable(GL_DEPTH_TEST);
    glMatrixMode(GL_PROJECTION); glPushMatrix(); glLoadIdentity(); gluOrtho2D(0, 1280, 0, 720);
    glMatrixMode(GL_MODELVIEW); glPushMatrix(); glLoadIdentity();
    glColor3f(0, 1, 0);
    if (current_fov < 50.0f) { glBegin(GL_LINES); glVertex2f(0, 360); glVertex2f(1280, 360); glVertex2f(640, 0); glVertex2f(640, 720); glEnd(); } 
    else { glLineWidth(2.0f); glBegin(GL_LINES); glVertex2f(630, 360); glVertex2f(650, 360); glVertex2f(640, 350); glVertex2f(640, 370); glEnd(); }
    
    // --- HIT INDICATORS ---
    if (p->hit_feedback > 0) {
        if (p->hit_feedback >= 25) glColor3f(1.0f, 0.0f, 0.0f); // RED (Kill/High Dmg)
        else glColor3f(0.0f, 1.0f, 0.0f); // GREEN (Normal)
        
        glLineWidth(2.0f);
        draw_circle(640, 360, 20.0f, 16); // Hit Ring
        
        // DOUBLE RING FOR KILL
        if (p->hit_feedback >= 25) {
            draw_circle(640, 360, 28.0f, 16); // Outer Kill Ring
        }
    }

    glColor3f(0.2f, 0, 0); glRectf(50, 50, 250, 70); glColor3f(1.0f, 0, 0);
    glRectf(50, 50, 50 + (p->health * 2), 70);
    glColor3f(0, 0, 0.2f); glRectf(50, 80, 250, 100); glColor3f(0.2f, 0.2f, 1.0f);
    glRectf(50, 80, 50 + (p->shield * 2), 100);
    
    if (p->in_vehicle) {
        glColor3f(0.0f, 1.0f, 0.0f);
        draw_string("BUGGY ONLINE", 50, 120, 12);
    }
    
    float raw_speed = sqrtf(p->vx*p->vx + p->vz*p->vz);
    char vel_buf[32]; sprintf(vel_buf, "VEL: %.2f", raw_speed);
    glColor3f(1.0f, 1.0f, 0.0f); draw_string(vel_buf, 1100, 50, 8); 

    glEnable(GL_DEPTH_TEST); glMatrixMode(GL_PROJECTION); glPopMatrix(); glMatrixMode(GL_MODELVIEW); glPopMatrix();
}

void draw_scene(PlayerState *render_p) {
    glClearColor(0.02f, 0.02f, 0.05f, 1.0f); // DEEP SPACE BLUE BG
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT); glLoadIdentity();
    float cam_y = render_p->in_vehicle ? 8.0f : (render_p->crouching ? 2.5f : EYE_HEIGHT);
    float cam_z_off = render_p->in_vehicle ? 10.0f : 0.0f;
    
    float rad = -cam_yaw * 0.01745f;
    float cx = sinf(rad) * cam_z_off;
    float cz = cosf(rad) * cam_z_off;
    
    glRotatef(-cam_pitch, 1, 0, 0); glRotatef(-cam_yaw, 0, 1, 0);
    glTranslatef(-(render_p->x - cx), -(render_p->y + cam_y), -(render_p->z - cz));
    
    draw_grid(); 
    update_and_draw_trails();
    draw_map();
    if (render_p->in_vehicle) draw_player_3rd(render_p);
    for(int i=1; i<MAX_CLIENTS; i++) if(local_state.players[i].active && i != my_client_id) draw_player_3rd(&local_state.players[i]);
    draw_weapon_p(render_p); draw_hud(render_p);
}

void net_init() {
    #ifdef _WIN32
    WSADATA wsa; WSAStartup(MAKEWORD(2,2), &wsa);
    #endif
    sock = socket(AF_INET, SOCK_DGRAM, 0);
    #ifdef _WIN32
    u_long mode = 1;
    ioctlsocket(sock, FIONBIO, &mode);
    #else
    int flags = fcntl(sock, F_GETFL, 0); fcntl(sock, F_SETFL, flags | O_NONBLOCK);
    #endif
}

void net_connect() {
    struct hostent *he = gethostbyname(SERVER_HOST);
    if (he) {
        server_addr.sin_family = AF_INET; 
        server_addr.sin_port = htons(SERVER_PORT); 
        memcpy(&server_addr.sin_addr, he->h_addr_list[0], he->h_length);
        char buffer[128];
        NetHeader *h = (NetHeader*)buffer;
        h->type = PACKET_CONNECT;
        sendto(sock, buffer, sizeof(NetHeader), 0, (struct sockaddr*)&server_addr, sizeof(server_addr));
        printf("Connected to %s...\n", SERVER_HOST);
    } else {
        printf("Failed to resolve %s\n", SERVER_HOST);
    }
}

UserCmd client_create_cmd(float fwd, float str, float yaw, float pitch, int shoot, int jump, int crouch, int reload, int use, int wpn_idx) {
    UserCmd cmd;
    memset(&cmd, 0, sizeof(UserCmd));
    static int seq = 0; cmd.sequence = ++seq; cmd.timestamp = SDL_GetTicks();
    cmd.yaw = yaw; cmd.pitch = pitch;
    cmd.fwd = fwd; cmd.str = str;
    if(shoot) cmd.buttons |= BTN_ATTACK; if(jump) cmd.buttons |= BTN_JUMP;
    if(crouch) cmd.buttons |= BTN_CROUCH;
    if(reload) cmd.buttons |= BTN_RELOAD;
    if(use) cmd.buttons |= BTN_USE;
    cmd.weapon_idx = wpn_idx; return cmd;
}

void net_send_cmd(UserCmd cmd) {
    char packet_data[256];
    int cursor = 0;
    NetHeader head; head.type = PACKET_USERCMD;
    head.client_id = 0; 
    memcpy(packet_data + cursor, &head, sizeof(NetHeader)); cursor += sizeof(NetHeader);
    unsigned char count = 1;
    memcpy(packet_data + cursor, &count, 1); cursor += 1;
    memcpy(packet_data + cursor, &cmd, sizeof(UserCmd)); cursor += sizeof(UserCmd);
    sendto(sock, packet_data, cursor, 0, (struct sockaddr*)&server_addr, sizeof(server_addr));
}

void net_process_snapshot(char *buffer, int len) {
    int cursor = sizeof(NetHeader);
    unsigned char count = *(unsigned char*)(buffer + cursor); cursor++;
    
    for(int i=0; i<count; i++) {
        NetPlayer *np = (NetPlayer*)(buffer + cursor);
        cursor += sizeof(NetPlayer);
        
        int id = np->id;
        if (id > 0 && id < MAX_CLIENTS) {
            PlayerState *p = &local_state.players[id];
            p->active = 1;
            p->x = np->x; p->y = np->y; p->z = np->z;
            p->yaw = np->yaw; p->pitch = np->pitch;
            p->health = np->health;
            p->current_weapon = np->current_weapon;
            p->is_shooting = np->is_shooting;
            p->in_vehicle = np->in_vehicle;
            
            // --- SYNC HIT MARKER ---
            if (id == my_client_id) {
                if (np->hit_feedback > p->hit_feedback) p->hit_feedback = np->hit_feedback;
            } else {
                 p->hit_feedback = np->hit_feedback;
            }

            if (p->is_shooting) p->recoil_anim = 1.0f;
        } else if (id == 0) {
            local_state.players[0].ammo[local_state.players[0].current_weapon] = np->ammo;
            local_state.players[0].in_vehicle = np->in_vehicle; 
        }
    }
}

void net_tick() {
    char buffer[4096];
    struct sockaddr_in sender;
    socklen_t slen = sizeof(sender);
    int len = recvfrom(sock, buffer, 4096, 0, (struct sockaddr*)&sender, &slen);
    while (len > 0) {
        NetHeader *head = (NetHeader*)buffer;
        if (head->type == PACKET_SNAPSHOT) {
            net_process_snapshot(buffer, len);
        }
        if (head->type == PACKET_WELCOME) {
            my_client_id = head->client_id;
            printf("✅ JOINED SERVER AS CLIENT ID: %d\n", my_client_id);
        }
        len = recvfrom(sock, buffer, 4096, 0, (struct sockaddr*)&sender, &slen);
    }
}

int main(int argc, char* argv[]) {
    for(int i=1; i<argc; i++) {
        if(strcmp(argv[i], "--host") == 0 && i+1<argc) {
            strncpy(SERVER_HOST, argv[++i], 63);
        }
    }

    SDL_Init(SDL_INIT_VIDEO);
    SDL_Window *win = SDL_CreateWindow("SHANKPIT [BUILD 173 - NEON BRUTALISM]", 100, 100, 1280, 720, SDL_WINDOW_OPENGL);
    SDL_GL_CreateContext(win);
    net_init();
    
    local_init_match(1, 0);
    
    int running = 1;
    while(running) {
        SDL_Event e;
        while(SDL_PollEvent(&e)) {
            if(e.type == SDL_QUIT) running = 0;
            if (e.type == SDL_WINDOWEVENT && e.window.event == SDL_WINDOWEVENT_FOCUS_GAINED && app_state != STATE_LOBBY) SDL_SetRelativeMouseMode(SDL_TRUE);
            if (e.type == SDL_MOUSEBUTTONDOWN && app_state != STATE_LOBBY) SDL_SetRelativeMouseMode(SDL_TRUE);
            
            if (app_state == STATE_LOBBY) {
                if(e.type == SDL_KEYDOWN) {
                    if (e.key.keysym.sym == SDLK_d) { app_state = STATE_GAME_LOCAL; local_init_match(1, MODE_DEATHMATCH); }
                    if (e.key.keysym.sym == SDLK_b) { app_state = STATE_GAME_LOCAL; local_init_match(8, MODE_DEATHMATCH); }
                    if (e.key.keysym.sym == SDLK_k) { app_state = STATE_GAME_LOCAL; local_init_match(8, MODE_EVOLUTION); }
                    
                    if (e.key.keysym.sym == SDLK_j) { 
                        app_state = STATE_GAME_NET;
                        net_connect(); 
                        SDL_SetRelativeMouseMode(SDL_TRUE);
                        glMatrixMode(GL_PROJECTION); glLoadIdentity(); gluPerspective(75.0, 1280.0/720.0, 0.1, Z_FAR); 
                        glMatrixMode(GL_MODELVIEW); glEnable(GL_DEPTH_TEST);
                    }
                    
                    if (app_state == STATE_GAME_LOCAL) {
                        SDL_SetRelativeMouseMode(SDL_TRUE);
                        glMatrixMode(GL_PROJECTION); glLoadIdentity(); gluPerspective(75.0, 1280.0/720.0, 0.1, Z_FAR); 
                        glMatrixMode(GL_MODELVIEW); glEnable(GL_DEPTH_TEST);
                    }
                }
            } else {
                if(e.type == SDL_KEYDOWN && e.key.keysym.sym == SDLK_ESCAPE) {
                    app_state = STATE_LOBBY;
                    SDL_SetRelativeMouseMode(SDL_FALSE);
                    glDisable(GL_DEPTH_TEST); glMatrixMode(GL_PROJECTION); glLoadIdentity(); gluOrtho2D(0, 1280, 0, 720); glMatrixMode(GL_MODELVIEW);
                }
                if(e.type == SDL_MOUSEMOTION) {
                    float sens = (current_fov < 50.0f) ? 0.05f : 0.15f; 
                    cam_yaw -= e.motion.xrel * sens;
                    if(cam_yaw > 360) cam_yaw -= 360; if(cam_yaw < 0) cam_yaw += 360;
                    cam_pitch -= e.motion.yrel * sens;
                    if(cam_pitch > 89) cam_pitch = 89; if(cam_pitch < -89) cam_pitch = -89;
                }
            }
        }
        if (app_state != STATE_LOBBY) SDL_SetRelativeMouseMode(SDL_TRUE);
        if (app_state == STATE_LOBBY) {
             glClearColor(0.02f, 0.02f, 0.05f, 1.0f); // Dark Lobby
             glClear(GL_COLOR_BUFFER_BIT);
             glLoadIdentity(); glColor3f(0, 1, 1); // CYAN TEXT
             draw_string("SHANKPIT", 400, 500, 20);
             draw_string("D: DEMO", 400, 400, 10);
             draw_string("B: BATTLE", 400, 350, 10);
             draw_string("J: JOIN S.FARTHQ.COM", 400, 300, 10);
             SDL_GL_SwapWindow(win);
        } 
        else {
            const Uint8 *k = SDL_GetKeyboardState(NULL);
            float fwd=0, str=0;
            if(k[SDL_SCANCODE_W]) fwd-=1; if(k[SDL_SCANCODE_S]) fwd+=1;
            if(k[SDL_SCANCODE_D]) str+=1; if(k[SDL_SCANCODE_A]) str-=1;
            int jump = k[SDL_SCANCODE_SPACE]; int crouch = k[SDL_SCANCODE_LCTRL];
            int shoot = (SDL_GetMouseState(NULL, NULL) & SDL_BUTTON(SDL_BUTTON_LEFT));
            int reload = k[SDL_SCANCODE_R];
            int use = k[SDL_SCANCODE_E];
            if(k[SDL_SCANCODE_1]) wpn_req=0; if(k[SDL_SCANCODE_2]) wpn_req=1;
            if(k[SDL_SCANCODE_3]) wpn_req=2; if(k[SDL_SCANCODE_4]) wpn_req=3; if(k[SDL_SCANCODE_5]) wpn_req=4;

            float target_fov = (local_state.players[0].current_weapon == WPN_SNIPER && (SDL_GetMouseState(NULL, NULL) & SDL_BUTTON(SDL_BUTTON_RIGHT))) ? 20.0f : 75.0f;
            current_fov += (target_fov - current_fov) * 0.2f;
            glMatrixMode(GL_PROJECTION); glLoadIdentity(); gluPerspective(current_fov, 1280.0/720.0, 0.1, Z_FAR); 
            glMatrixMode(GL_MODELVIEW);
            if (app_state == STATE_GAME_NET) {
                local_update(fwd, str, cam_yaw, cam_pitch, shoot, wpn_req, jump, crouch, reload, NULL, 0);
                UserCmd cmd = client_create_cmd(fwd, str, cam_yaw, cam_pitch, shoot, jump, crouch, reload, use, wpn_req);
                net_send_cmd(cmd);
                net_tick();
            } else {
                local_state.players[0].in_use = use;
                if (use && local_state.players[0].vehicle_cooldown == 0) {
                     local_state.players[0].in_vehicle = !local_state.players[0].in_vehicle;
                     local_state.players[0].vehicle_cooldown = 30;
                }
                if(local_state.players[0].vehicle_cooldown > 0) local_state.players[0].vehicle_cooldown--;
                local_update(fwd, str, cam_yaw, cam_pitch, shoot, wpn_req, jump, crouch, reload, NULL, 0);
            }
            draw_scene(&local_state.players[0]);
            SDL_GL_SwapWindow(win);
        }
        SDL_Delay(16);
    }
    SDL_Quit();
    return 0;
}
--- FILE END: apps/lobby/src/main.c ---
--- FILE START: apps/server/src/main.c ---
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <math.h>

#ifdef _WIN32
    #include <winsock2.h>
    #include <ws2tcpip.h>
    #pragma comment(lib, "ws2_32.lib")
#else
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    #include <unistd.h>
    #include <fcntl.h>
#endif

#include "../../../packages/common/protocol.h"
#include "../../../packages/common/physics.h"
#include "../../../packages/simulation/local_game.h"

int sock = -1;
struct sockaddr_in bind_addr;
unsigned int client_last_seq[MAX_CLIENTS]; 

unsigned int get_server_time() {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (unsigned int)(ts.tv_sec * 1000 + ts.tv_nsec / 1000000);
}

void server_net_init() {
    setbuf(stdout, NULL);
    #ifdef _WIN32
    WSADATA wsa; WSAStartup(MAKEWORD(2,2), &wsa);
    #endif
    sock = socket(AF_INET, SOCK_DGRAM, 0);
    #ifdef _WIN32
    u_long mode = 1; ioctlsocket(sock, FIONBIO, &mode);
    #else
    int flags = fcntl(sock, F_GETFL, 0); fcntl(sock, F_SETFL, flags | O_NONBLOCK);
    #endif
    bind_addr.sin_family = AF_INET;
    bind_addr.sin_port = htons(6969); 
    bind_addr.sin_addr.s_addr = INADDR_ANY;
    if (bind(sock, (struct sockaddr*)&bind_addr, sizeof(bind_addr)) < 0) {
        printf("FAILED TO BIND PORT 6969\n");
        exit(1);
    } else {
        printf("SERVER LISTENING ON PORT 6969\nWaiting...\n");
    }
}

void process_user_cmd(int client_id, UserCmd *cmd) {
    if (cmd->sequence <= client_last_seq[client_id]) return; 
    PlayerState *p = &local_state.players[client_id];
    p->yaw = cmd->yaw;
    p->pitch = cmd->pitch;
    p->in_fwd = cmd->fwd;
    p->in_strafe = cmd->str;
    p->in_jump = (cmd->buttons & BTN_JUMP);
    p->in_shoot = (cmd->buttons & BTN_ATTACK);
    p->crouching = (cmd->buttons & BTN_CROUCH);
    p->in_reload = (cmd->buttons & BTN_RELOAD);
    p->in_use = (cmd->buttons & BTN_USE);
    if (cmd->weapon_idx >= 0 && cmd->weapon_idx < MAX_WEAPONS) p->current_weapon = cmd->weapon_idx;
    client_last_seq[client_id] = cmd->sequence;
}

void server_handle_packet(struct sockaddr_in *sender, char *buffer, int size) {
    if (size < sizeof(NetHeader)) return;
    NetHeader *head = (NetHeader*)buffer;
    int client_id = -1;
    
    for(int i=1; i<MAX_CLIENTS; i++) {
        if (local_state.client_active[i] && 
            memcmp(&local_state.clients[i].sin_addr, &sender->sin_addr, sizeof(struct in_addr)) == 0 &&
            local_state.clients[i].sin_port == sender->sin_port) {
            client_id = i;
            break;
        }
    }
    
    if (client_id == -1) {
        if (head->type == PACKET_CONNECT) {
            char *ip_str = inet_ntoa(sender->sin_addr);
            for(int i=1; i<MAX_CLIENTS; i++) {
                if (!local_state.client_active[i]) {
                    client_id = i;
                    local_state.client_active[i] = 1;
                    local_state.clients[i] = *sender;
                    local_state.players[i].active = 1;
                    phys_respawn(&local_state.players[i], get_server_time());
                    printf("CLIENT %d CONNECTED (%s)\n", client_id, ip_str);
                    NetHeader h;
                    h.type = PACKET_WELCOME; h.client_id = client_id; 
                    h.sequence = 0; h.timestamp = get_server_time(); h.entity_count = 0;
                    sendto(sock, (char*)&h, sizeof(NetHeader), 0, (struct sockaddr*)sender, sizeof(struct sockaddr_in));
                    break;
                }
            }
        }
    }
    
    if (client_id != -1 && head->type == PACKET_USERCMD) {
        int cursor = sizeof(NetHeader);
        unsigned char count = *(unsigned char*)(buffer + cursor); cursor += 1;
        if (size >= cursor + (count * sizeof(UserCmd))) {
            UserCmd *cmds = (UserCmd*)(buffer + cursor);
            for (int i = count - 1; i >= 0; i--) process_user_cmd(client_id, &cmds[i]);
            local_state.players[client_id].active = 1;
        }
    }
}

void server_broadcast() {
    char buffer[4096];
    int cursor = 0;
    NetHeader head;
    head.type = PACKET_SNAPSHOT; head.client_id = 0; 
    head.sequence = local_state.server_tick; head.timestamp = get_server_time();
    
    unsigned char count = 0;
    for(int i=0; i<MAX_CLIENTS; i++) if (local_state.players[i].active) count++;
    head.entity_count = count;
    
    memcpy(buffer + cursor, &head, sizeof(NetHeader)); cursor += sizeof(NetHeader);
    memcpy(buffer + cursor, &count, 1); cursor += 1;
    
    for(int i=0; i<MAX_CLIENTS; i++) {
        PlayerState *p = &local_state.players[i];
        if (p->active) {
            NetPlayer np;
            np.id = (unsigned char)i;
            np.x = p->x; np.y = p->y; np.z = p->z;
            np.yaw = p->yaw; np.pitch = p->pitch;
            np.current_weapon = (unsigned char)p->current_weapon;
            np.state = (unsigned char)p->state;
            np.health = (unsigned char)p->health;
            np.shield = (unsigned char)p->shield;
            np.is_shooting = (unsigned char)p->is_shooting;
            np.crouching = (unsigned char)p->crouching;
            np.reward_feedback = p->accumulated_reward;
            np.ammo = (unsigned char)p->ammo[p->current_weapon];
            np.in_vehicle = (unsigned char)p->in_vehicle;
            np.hit_feedback = (unsigned char)p->hit_feedback; // <--- SYNC HIT
            
            p->accumulated_reward = 0;
            memcpy(buffer + cursor, &np, sizeof(NetPlayer)); cursor += sizeof(NetPlayer);
        }
    }
    
    for(int i=1; i<MAX_CLIENTS; i++) {
        if (local_state.client_active[i]) {
            sendto(sock, buffer, cursor, 0, (struct sockaddr*)&local_state.clients[i], sizeof(struct sockaddr_in));
        }
    }
}

int main() {
    server_net_init();
    local_init_match(1, 0); 
    int running = 1;
    unsigned int tick = 0;
    
    while(running) {
        char buffer[1024];
        struct sockaddr_in sender;
        socklen_t slen = sizeof(sender);
        int len = recvfrom(sock, buffer, 1024, 0, (struct sockaddr*)&sender, &slen);
        while (len > 0) {
            server_handle_packet(&sender, buffer, len);
            len = recvfrom(sock, buffer, 1024, 0, (struct sockaddr*)&sender, &slen);
        }
        
        unsigned int now = get_server_time();
        int active_count = 0;
        
        for(int i=0; i<MAX_CLIENTS; i++) {
            PlayerState *p = &local_state.players[i];
            if (p->active) active_count++;
            
            if (p->state == STATE_DEAD) {
               if (local_state.game_mode != MODE_SURVIVAL && now > p->respawn_time) {
                   phys_respawn(p, now);
               }
            }
            
            if (p->active && p->state != STATE_DEAD) {
                if (p->in_use && p->vehicle_cooldown == 0) {
                    p->in_vehicle = !p->in_vehicle;
                    p->vehicle_cooldown = 30; 
                    printf("Client %d Toggle Vehicle: %d\n", i, p->in_vehicle);
                }
                if (p->vehicle_cooldown > 0) p->vehicle_cooldown--;
                float rad = p->yaw * 3.14159f / 180.0f;
                float wish_x = 0, wish_z = 0;
                float max_spd = MAX_SPEED;
                float acc = ACCEL;

                if (p->in_vehicle) {
                    wish_x = sinf(rad) * p->in_fwd;
                    wish_z = cosf(rad) * p->in_fwd;
                    max_spd = BUGGY_MAX_SPEED;
                    acc = BUGGY_ACCEL;
                } else {
                    wish_x = sinf(rad) * p->in_fwd + cosf(rad) * p->in_strafe;
                    wish_z = cosf(rad) * p->in_fwd - sinf(rad) * p->in_strafe;
                }
                
                float wish_speed = sqrtf(wish_x*wish_x + wish_z*wish_z);
                if (wish_speed > 1.0f) { wish_speed = 1.0f; wish_x/=wish_speed; wish_z/=wish_speed; }
                wish_speed *= max_spd;
                accelerate(p, wish_x, wish_z, wish_speed, acc);
                
                float g = p->in_vehicle ? BUGGY_GRAVITY : (p->in_jump ? GRAVITY_FLOAT : GRAVITY_DROP);
                p->vy -= g;
                if (p->in_jump && p->on_ground) { 
                     p->y += 0.1f;
                     p->vy += JUMP_FORCE; 
                }
            }
            update_entity(p, 0.016f, NULL, now);
        }
        server_broadcast();
        if (tick % 300 == 0) printf("[STATUS] Tick: %d | Clients: %d\n", tick, active_count);
        local_state.server_tick++;
        #ifdef _WIN32
        Sleep(16);
        #else
        usleep(16000);
        #endif
        tick++;
    }
    return 0;
}
--- FILE END: apps/server/src/main.c ---
--- FILE START: apps/client/bot_main.c ---
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
#include <time.h>

#ifdef _WIN32
    #include <winsock2.h>
    #include <ws2tcpip.h>
    #pragma comment(lib, "ws2_32.lib")
#else
    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    #include <unistd.h>
    #include <fcntl.h>
#endif

#include "protocol.h"
#include "physics.h"

// --- BOT STATE ---
int sock = -1;
struct sockaddr_in server_addr;
unsigned int bot_seq = 0;
float bot_x = 0, bot_y = 10, bot_z = 0;
float bot_yaw = 0;

// History for stuffing
#define HISTORY_SIZE 64
UserCmd history[HISTORY_SIZE];

void init_network(const char* ip, int port) {
    #ifdef _WIN32
    WSADATA wsa; WSAStartup(MAKEWORD(2,2), &wsa);
    #endif
    
    sock = socket(AF_INET, SOCK_DGRAM, 0);
    
    // Non-blocking
    #ifdef _WIN32
    u_long mode = 1; ioctlsocket(sock, FIONBIO, &mode);
    #else
    int flags = fcntl(sock, F_GETFL, 0); fcntl(sock, F_SETFL, flags | O_NONBLOCK);
    #endif

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(port);
    server_addr.sin_addr.s_addr = inet_addr(ip);
    
    printf("[BOT] Network Initialized. Target: %s:%d\n", ip, port);
}

// --- LOGIC: The "Brain" ---
// This mimics client_create_cmd but driven by Math instead of Keyboard
UserCmd bot_think(int tick) {
    UserCmd cmd;
    memset(&cmd, 0, sizeof(UserCmd));
    
    cmd.sequence = ++bot_seq;
    cmd.timestamp = tick * 16;
    cmd.msec = 16;
    
    // BEHAVIOR: Run in a circle
    bot_yaw += 2.0f;
    if (bot_yaw > 360) bot_yaw -= 360;
    
    cmd.yaw = bot_yaw;
    cmd.pitch = 0;
    
    // Always move forward
    cmd.fwd = 1.0f; 
    cmd.str = 0.0f;
    
    // Randomly Jump or Shoot
    if (tick % 60 == 0) cmd.buttons |= BTN_JUMP;
    if (tick % 120 == 0) cmd.buttons |= BTN_ATTACK;
    
    return cmd;
}

void bot_send(UserCmd cmd) {
    // 1. Store
    history[cmd.sequence % HISTORY_SIZE] = cmd;
    
    // 2. Pack (Stuffing Logic)
    char buffer[1024];
    int cursor = 0;
    
    NetHeader head;
    head.type = PACKET_USERCMD;
    head.client_id = 999; // ID for "Bot"
    memcpy(buffer + cursor, &head, sizeof(NetHeader)); cursor += sizeof(NetHeader);
    
    // Redundancy
    int count = 1;
    if (cmd.sequence > 1) count++;
    if (cmd.sequence > 2) count++;
    unsigned char c = (unsigned char)count;
    memcpy(buffer + cursor, &c, 1); cursor += 1;
    
    for(int i=0; i<count; i++) {
        int slot = (cmd.sequence - i) % HISTORY_SIZE;
        memcpy(buffer + cursor, &history[slot], sizeof(UserCmd));
        cursor += sizeof(UserCmd);
    }
    
    sendto(sock, buffer, cursor, 0, (struct sockaddr*)&server_addr, sizeof(server_addr));
}

int main(int argc, char* argv[]) {
    const char* ip = "127.0.0.1";
    int port = 6969;
    
    if (argc > 1) ip = argv[1];
    
    init_network(ip, port);
    
    printf("[BOT] Starting Loop (60Hz)...\n");
    printf("[BOT] FORMAT: Seq | Yaw | Action\n");
    
    int tick = 0;
    while(1) {
        // 1. THINK
        UserCmd cmd = bot_think(tick);
        
        // 2. ACT (Send)
        bot_send(cmd);
        
        // 3. LOG (Chatty)
        if (tick % 60 == 0) { // Log once per second
            char action[32] = "RUN";
            if (cmd.buttons & BTN_JUMP) strcpy(action, "JUMP");
            if (cmd.buttons & BTN_ATTACK) strcpy(action, "SHOOT");
            
            printf("[BOT] Seq: %5d | Yaw: %6.1f | Act: %s | Packet Size: %lu\n", 
                   cmd.sequence, cmd.yaw, action, 
                   sizeof(NetHeader) + 1 + (3*sizeof(UserCmd))); // Approx size with stuffing
        }
        
        // 4. WAIT (Simulate 60Hz)
        // Simple sleep for now
        #ifdef _WIN32
        Sleep(16);
        #else
        usleep(16000);
        #endif
        
        tick++;
    }
    return 0;
}
--- FILE END: apps/client/bot_main.c ---
`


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