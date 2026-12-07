"""
Voxel Lily Bouquet
Created by Lenda Almalki (ليندا المالكي)
Instagram: @LENDA_ALM   TikTok: @LOLIA_I
(c) 2026 Lenda Almalki. All rights reserved.

A high-detail LEGO-style lily bouquet.

Install:  py -m pip install pygame-ce PyOpenGL numpy
Run:      py lily_bouquet.py   (or the Run Python File button in VS Code)

Controls:
  Mouse drag  rotate        Scroll    zoom
  Space       pause spin    R         new random bouquet
  1 / 2 / 3 / 4   style: stargazer / white / pink / mix
  S           save PNG      Esc       quit
"""
import math
import os
import random

import numpy as np
import pygame
from OpenGL.GL import *

# ================================================================ palette
def hexc(h):
    return np.array([int(h[i:i + 2], 16) / 255 for i in (1, 3, 5)])

def mix(a, b, t):
    t = min(1.0, max(0.0, t))
    return a * (1 - t) + b * t

WHITE        = hexc("#fbf8f3")
CREAM        = hexc("#fff3e2")
PINK_LIGHT   = hexc("#f9c9d8")
PINK         = hexc("#ee7fa6")
PINK_DEEP    = hexc("#c4245b")
SPOT         = hexc("#7a1040")
THROAT       = hexc("#eef3b8")
THROAT_GREEN = hexc("#b5d47a")
FILAMENT     = hexc("#dfe9a8")
ANTHER       = hexc("#a4431a")
PISTIL       = hexc("#8bad48")
BUD_GREEN    = hexc("#9cc86a")
LEAF         = hexc("#4f9b40")
LEAF_DARK    = hexc("#2e6b2b")
LEAF_LIGHT   = hexc("#7dbb5c")
STEM         = hexc("#5ba245")
STEM_CUT     = hexc("#c2e19a")
PAPER        = hexc("#f2bfcc")
PAPER_LIGHT  = hexc("#fde4ea")
PAPER_INNER  = hexc("#fffaf4")
RIBBON       = hexc("#d6427a")
RIBBON_LIGHT = hexc("#f27aa5")
RIBBON_DARK  = hexc("#a02757")
GYP_WHITE    = hexc("#ffffff")

STYLES = ["stargazer", "white", "pink", "mix"]

SCALE = 2            # bricks per unit: 2 = detailed, 1 = fast/chunky, 3 = very fine
STEP = 1 / SCALE


# ================================================================ voxel model
class Model:
    def __init__(self):
        self.v = {}

    def put(self, p, c, jitter=0.02):
        j = random.uniform(-jitter, jitter)
        key = (int(round(p[0] * SCALE)), int(round(p[1] * SCALE)), int(round(p[2] * SCALE)))
        self.v[key] = tuple(float(min(1, max(0, ch + j))) for ch in c)

    def put_soft(self, p, c, jitter=0.02):
        """Only fills empty cells (used for back layers so fronts stay clean)."""
        key = (int(round(p[0] * SCALE)), int(round(p[1] * SCALE)), int(round(p[2] * SCALE)))
        if key not in self.v:
            self.put(p, c, jitter)


def unit(v):
    return v / np.linalg.norm(v)


def basis(n):
    h = np.array([0.0, 1.0, 0.0]) if abs(n[1]) < 0.95 else np.array([1.0, 0.0, 0.0])
    a = unit(np.cross(n, h))
    return a, np.cross(n, a)


def frange(a, b, step):
    return np.arange(a, b + 1e-9, step)


# ---------------------------------------------------------------- wrapper
H_WRAP = 38

def wrap_r(y):
    return 4 + y * 0.45

def wrapper(m):
    for y in frange(0, H_WRAP + 10, STEP):
        r = wrap_r(y)
        R = int(r) + 4
        for x in frange(-R, R, STEP):
            for z in frange(-R, R, STEP):
                d = math.hypot(x, z)
                ang = math.atan2(z, x)
                fold = abs(math.sin(ang * 6))                       # pleats
                r_out = r + 1.1 * fold
                top_out = H_WRAP + 4 * abs(math.sin(ang * 3))        # scalloped edge
                top_in = H_WRAP + 7 * abs(math.sin(ang * 3 + 0.6))
                if y <= top_out and r_out - 2.2 <= d <= r_out:
                    edge = max(0, y - (top_out - 3)) / 3            # lighter rim
                    m.put((x, y, z), mix(mix(PAPER, PAPER_LIGHT, fold * 0.8), PAPER_LIGHT, edge), 0.01)
                elif top_out < y <= top_in and r - 2.5 <= d <= r - 1.2:
                    m.put((x, y, z), mix(PAPER_INNER, CREAM, fold), 0.01)


# ---------------------------------------------------------------- ribbon + bow
def ribbon(m):
    y0, y1 = 10, 14
    for y in frange(y0, y1, STEP):
        r = wrap_r(y) + 1.8
        R = int(r) + 2
        sheen = 1 - abs((y - (y0 + y1) / 2) / ((y1 - y0) / 2))
        for x in frange(-R, R, STEP):
            for z in frange(-R, R, STEP):
                if r - 1.6 <= math.hypot(x, z) <= r:
                    m.put((x, y, z), mix(RIBBON_DARK, RIBBON_LIGHT, sheen), 0.01)

    cy = 12.5
    fz = wrap_r(cy) + 2.6
    for side in (-1, 1):                                   # two filled bow loops
        for u in frange(0, 1, 0.03 * STEP):                       # along the loop
            half = 3.2 * math.sin(math.pi * u) ** 0.7 + 0.5
            x = side * (1.5 + u * 8)
            yc = cy + 1.0 + u * 5.5
            for v in frange(-half, half, 0.5 * STEP):
                depth = 1.8 * math.sin(math.pi * u) * (1 - (v / half) ** 2)
                shade = 0.35 + 0.65 * (1 - abs(v) / half) * (0.6 + 0.4 * (v > 0))
                for dz in (0, -1):
                    m.put((x, yc + v, fz + depth + dz), mix(RIBBON_DARK, RIBBON_LIGHT, shade if dz == 0 else 0), 0.01)
    for x in frange(-2, 2, STEP):                             # knot
        for y in frange(cy - 2, cy + 3, STEP):
            m.put((x, y, fz + 2), mix(RIBBON, RIBBON_LIGHT, 0.5 - abs(x) * 0.2), 0.01)
            m.put((x, y, fz + 1), RIBBON_DARK, 0.01)
    for side in (-1, 1):                                   # tails with notched ends
        for t in frange(0, 15, 0.5 * STEP):
            cx = side * (1.5 + t * 0.4)
            y = cy - 2 - t
            for w in frange(-1.6, 1.6, 0.5 * STEP):
                if t > 13.5 and abs(w) < 0.7:
                    continue
                m.put((cx + w, y, fz + 1.5 - t * 0.1), mix(RIBBON_LIGHT, RIBBON_DARK, abs(w) / 2 + t / 40), 0.01)


# ---------------------------------------------------------------- stems
def stems(m):
    spots = [(0, 0)] + [(3.2 * math.cos(a), 3.2 * math.sin(a)) for a in np.linspace(0, 2 * math.pi, 8, endpoint=False)]
    for sx, sz in spots:
        bottom = -18 + random.randint(0, 2)
        for y in frange(bottom, 0, STEP):
            for x in frange(-1.2, 1.2, 0.6 * STEP):
                for z in frange(-1.2, 1.2, 0.6 * STEP):
                    if x * x + z * z <= 1.5:
                        m.put((sx + x, y, sz + z), STEM_CUT if y == bottom else STEM, 0.02)


# ---------------------------------------------------------------- greenery
def foliage_shell(m, c, R):
    for x in frange(-R, R, STEP):
        for y in frange(-6, R, STEP):
            for z in frange(-R, R, STEP):
                d = math.sqrt(x * x + y * y + z * z)
                if R - 4 <= d <= R - 1.5:
                    m.put(c + (x, y, z), random.choice([LEAF, LEAF, LEAF_DARK, LEAF_LIGHT]), 0.03)


def leaf(m, base, direction, length):
    direction = unit(direction)
    side, _ = basis(direction)
    down = np.array([0, -1.0, 0])
    for t in frange(0, 1, 0.4 * STEP / length):
        w = length * 0.13 * math.sin(math.pi * t) ** 0.8
        p0 = base + direction * t * length + down * (t * t * length * 0.25)
        for u in frange(-w, w, 0.4 * STEP):
            col = LEAF_DARK if abs(u) < 0.45 else mix(LEAF, LEAF_LIGHT, abs(u) / (w + 0.01) * (u > 0))
            m.put(p0 + side * u, col, 0.02)


def gypsophila(m, base, n):
    """Baby's breath: thin stalk and a cloud of tiny white blossoms."""
    for t in frange(0, 4, 0.5 * STEP):
        m.put(base + n * t, LEAF_LIGHT, 0.02)
    tip = base + n * 4
    for _ in range(random.randint(5, 9)):
        off = np.array([random.uniform(-2.2, 2.2), random.uniform(-1, 2), random.uniform(-2.2, 2.2)])
        col = mix(GYP_WHITE, CREAM, random.random() * 0.4)
        for dd in ((0, 0, 0), (STEP, 0, 0), (0, STEP, 0), (0, 0, STEP)):
            m.put(tip + off + np.array(dd), col, 0.02)


# ---------------------------------------------------------------- lily
def petal_color(style, t, s, inner):
    if t < 0.16:
        return mix(THROAT_GREEN, THROAT, t / 0.16)
    if style == "stargazer":
        c = mix(PINK_DEEP, PINK, s / 0.45) if s < 0.45 else mix(PINK, WHITE, (s - 0.45) / 0.5)
        c = mix(c, PINK_LIGHT, max(0, t - 0.82) * 2.5)
        if 0.18 < t < 0.6 and s < 0.65 and random.random() < 0.045:
            c = SPOT
        return c
    if style == "pink":
        c = mix(PINK_DEEP, PINK_LIGHT, s * 0.9)
        return mix(c, WHITE, max(0, s - 0.85) * 4)
    # white lily: green-yellow centre vein, blush edges so petals stay distinct
    if s < 0.16:
        return mix(THROAT_GREEN, THROAT, t)
    if s > 0.8:
        return mix(CREAM, PINK_LIGHT, (s - 0.8) * 3)
    c = mix(WHITE, CREAM, 0.35 if inner else 0)
    if 0.18 < t < 0.5 and s < 0.5 and random.random() < 0.03:
        c = PINK
    return c


def lily(m, c, n, L, style):
    n = unit(n)
    a, b = basis(n)
    spin = random.uniform(0, math.pi)
    for k in range(6):
        inner = k % 2 == 1
        phi = spin + k * math.pi / 3
        d = math.cos(phi) * a + math.sin(phi) * b       # petal heading
        side = np.cross(n, d)
        length = L * (0.93 if inner else 1.0)
        wmax = L * (0.17 if inner else 0.2)
        p = c + d * 1.0
        ds = 0.32 * STEP
        steps = int(length / ds)
        for i in range(steps):
            t = i / steps
            theta = math.radians(48 + 52 * t ** 1.4)     # open star, tip curls back slightly
            tangent = math.cos(theta) * n + math.sin(theta) * d
            p = p + tangent * ds
            surf_n = np.cross(side, tangent)              # petal surface normal
            w = wmax * math.sin(math.pi * min(t * 1.05, 1)) ** 0.75 + 0.4
            for u in frange(-w, w, 0.32 * STEP):
                s = abs(u) / w
                cup = -0.12 * w * (1 - s * s)                       # concave petal
                ruffle = 0.5 * math.sin(t * 22 + u) * s ** 4       # wavy edges
                q = p + side * u + surf_n * (cup + ruffle)
                col = petal_color(style, t, s, inner)
                m.put(q, col, 0.012)
                m.put_soft(q - surf_n * 0.5, col * 0.9, 0.012)
    # stamens
    for k in range(6):
        phi = spin + k * math.pi / 3 + math.pi / 6
        d = math.cos(phi) * a + math.sin(phi) * b
        p = c.copy()
        for i in range(int(L * 0.6 / (0.4 * STEP))):
            t = i / (L * 0.6 / (0.4 * STEP))
            theta = math.radians(25 + 35 * t)
            p = p + (math.cos(theta) * n + math.sin(theta) * d) * 0.4 * STEP
            m.put(p, FILAMENT, 0.01)
        side = np.cross(n, d)
        for u in frange(-1.2, 1.2, STEP):
            for h in frange(0, 0.6, STEP):
                m.put(p + side * u + n * (0.5 + h), ANTHER, 0.03)
    # pistil
    p = c.copy()
    for i in range(int(L * 0.7 / (0.4 * STEP))):
        p = p + n * 0.4 * STEP
        m.put(p, PISTIL, 0.01)
    for off in ((0, 0, 0), (1, 0, 0), (0, 0, 1), (-1, 0, 0), (0, 0, -1)):
        m.put(p + n * 0.8 + np.array(off), PISTIL * 0.85, 0.01)


def lily_bud(m, c, n, length, tip_col):
    n = unit(n)
    a, b = basis(n)
    bend = a * 0.04 * STEP
    axis = c.copy()
    direction = n.copy()
    for i in range(int(length / (0.4 * STEP))):
        t = i / (length / (0.4 * STEP))
        direction = unit(direction + bend)
        axis = axis + direction * 0.4 * STEP
        r = 2.6 * math.sin(math.pi * min(1, t ** 0.75)) + 0.3
        col = mix(BUD_GREEN, tip_col, (t - 0.15) * 1.6)
        for ang in frange(0, 2 * math.pi, 0.35 * STEP / max(r, 1)):
            ridge = abs(math.sin(ang * 1.5)) < 0.12
            q = axis + (math.cos(ang) * a + math.sin(ang) * b) * r
            m.put(q, col * (0.82 if ridge else 1.0), 0.015)


# ---------------------------------------------------------------- composition
def fib_points(count, min_y):
    golden = math.pi * (3 - math.sqrt(5))
    out = []
    for i in range(count):
        y = 1 - (i / (count - 1)) * 2
        r = math.sqrt(max(0, 1 - y * y))
        if y > min_y:
            out.append(np.array([math.cos(golden * i) * r, y, math.sin(golden * i) * r]))
    return out


def generate(seed, style="mix"):
    random.seed(seed)
    m = Model()
    stems(m)
    wrapper(m)
    ribbon(m)

    c = np.array([0.0, H_WRAP + 3.0, 0.0])
    R = 22
    foliage_shell(m, c, R)

    for n in fib_points(60, -0.35):                      # leaves around the rim
        if n[1] < 0.25 and random.random() < 0.55:
            leaf(m, c + n * (R - 4), n + np.array([0, 0.1, 0]), random.uniform(12, 16))

    for _ in range(130):                                 # baby's breath filler
        n = unit(np.array([random.gauss(0, 1), abs(random.gauss(0, 1)) + 0.1, random.gauss(0, 1)]))
        gypsophila(m, c + n * (R - 3), n)

    up = np.array([0, 1.0, 0])
    for _ in range(6):                                   # buds poking up between blooms
        n = unit(np.array([random.uniform(-1, 1), random.uniform(0.6, 1.4), random.uniform(-1, 1)]))
        tip = {"white": WHITE, "pink": PINK_LIGHT}.get(style, random.choice([PINK_LIGHT, WHITE, BUD_GREEN]))
        lily_bud(m, c + n * (R - 3), unit(n + up * 0.4), random.uniform(10, 14), tip)
    for i, n in enumerate(fib_points(20, -0.3)):        # open lilies
        st = style if style != "mix" else ["stargazer", "white", "stargazer", "pink"][i % 4]
        lily(m, c + n * (R - 0.5), unit(n + up * 0.15), random.uniform(11, 12.5), st)
    return m.v


# ================================================================ meshing (visible faces + ambient occlusion)
FACES = [
    ((0, 1, 0),  [(-1, 1, -1), (-1, 1, 1), (1, 1, 1), (1, 1, -1)]),
    ((0, -1, 0), [(-1, -1, -1), (1, -1, -1), (1, -1, 1), (-1, -1, 1)]),
    ((1, 0, 0),  [(1, -1, -1), (1, 1, -1), (1, 1, 1), (1, -1, 1)]),
    ((-1, 0, 0), [(-1, -1, -1), (-1, -1, 1), (-1, 1, 1), (-1, 1, -1)]),
    ((0, 0, 1),  [(-1, -1, 1), (1, -1, 1), (1, 1, 1), (-1, 1, 1)]),
    ((0, 0, -1), [(-1, -1, -1), (-1, 1, -1), (1, 1, -1), (1, -1, -1)]),
]
AO_LEVEL = (0.45, 0.65, 0.83, 1.0)
GAP = 0.485  # < 0.5 leaves thin seams between bricks


def build_mesh(vox):
    keys = np.array(list(vox.keys()), float)
    center = (keys.min(0) + keys.max(0)) / 2
    verts, cols, norms = [], [], []
    for (x, y, z), col in vox.items():
        for nrm, corners in FACES:
            nx, ny, nz = nrm
            if (x + nx, y + ny, z + nz) in vox:
                continue
            bx, by, bz = x + nx, y + ny, z + nz
            for cx, cy, cz in corners:
                # the two in-plane offsets of this corner
                ox, oy, oz = (0 if nx else cx), (0 if ny else cy), (0 if nz else cz)
                if nx:
                    s1, s2 = (bx, by + oy, bz), (bx, by, bz + oz)
                elif ny:
                    s1, s2 = (bx + ox, by, bz), (bx, by, bz + oz)
                else:
                    s1, s2 = (bx + ox, by, bz), (bx, by + oy, bz)
                a1, a2 = s1 in vox, s2 in vox
                a3 = (bx + ox, by + oy, bz + oz) in vox
                ao = 0 if (a1 and a2) else 3 - (a1 + a2 + a3)
                k = AO_LEVEL[ao]
                px = x + (0.5 * cx if nx else GAP * cx) - center[0]
                py = y + (0.5 * cy if ny else GAP * cy) - center[1]
                pz = z + (0.5 * cz if nz else GAP * cz) - center[2]
                verts.append((px, py, pz))
                cols.append((col[0] * k, col[1] * k, col[2] * k))
                norms.append(nrm)
    return (np.array(verts, np.float32), np.array(cols, np.float32),
            np.array(norms, np.float32))


# ================================================================ rendering
def setup_gl(W, H):
    glEnable(GL_DEPTH_TEST)
    try:
        glEnable(GL_MULTISAMPLE)
    except Exception:
        pass
    glClearColor(0.015, 0.015, 0.02, 1)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    near = 2.0
    t = math.tan(math.radians(34) / 2) * near
    glFrustum(-t * W / H, t * W / H, -t, t, near, 3000)
    glMatrixMode(GL_MODELVIEW)

    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_LIGHT1)
    glEnable(GL_COLOR_MATERIAL)
    glColorMaterial(GL_FRONT_AND_BACK, GL_AMBIENT_AND_DIFFUSE)
    glLightModelfv(GL_LIGHT_MODEL_AMBIENT, (0.45, 0.45, 0.47, 1))
    glLightfv(GL_LIGHT0, GL_DIFFUSE, (0.78, 0.76, 0.72, 1))     # warm key light
    glLightfv(GL_LIGHT0, GL_SPECULAR, (0.25, 0.25, 0.25, 1))
    glLightfv(GL_LIGHT1, GL_DIFFUSE, (0.18, 0.20, 0.26, 1))     # cool fill light
    glMaterialfv(GL_FRONT_AND_BACK, GL_SPECULAR, (0.35, 0.35, 0.35, 1))
    glMaterialf(GL_FRONT_AND_BACK, GL_SHININESS, 24)
    glEnableClientState(GL_VERTEX_ARRAY)
    glEnableClientState(GL_COLOR_ARRAY)
    glEnableClientState(GL_NORMAL_ARRAY)


def draw(mesh, yaw, pitch, dist):
    verts, cols, norms = mesh
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glLoadIdentity()
    glLightfv(GL_LIGHT0, GL_POSITION, (-0.5, 0.8, 1.0, 0))      # fixed to the camera
    glLightfv(GL_LIGHT1, GL_POSITION, (0.8, -0.2, -0.6, 0))
    glTranslatef(0, 0, -dist)
    glRotatef(pitch, 1, 0, 0)
    glRotatef(yaw, 0, 1, 0)
    glVertexPointer(3, GL_FLOAT, 0, verts)
    glColorPointer(3, GL_FLOAT, 0, cols)
    glNormalPointer(GL_FLOAT, 0, norms)
    glDrawArrays(GL_QUADS, 0, len(verts))


def screenshot(W, H, path):
    data = glReadPixels(0, 0, W, H, GL_RGB, GL_UNSIGNED_BYTE)
    img = pygame.transform.flip(pygame.image.frombuffer(data, (W, H), "RGB"), False, True)
    pygame.image.save(img, path)
    print("saved", path)


def main():
    pygame.init()
    # size the window to the screen and dock it on the right, so the code stays visible
    info = pygame.display.Info()
    H = int(info.current_h * 0.82)
    W = min(int(H * 0.9), int(info.current_w * 0.45))
    os.environ["SDL_VIDEO_WINDOW_POS"] = f"{info.current_w - W - 12},{int(info.current_h * 0.06)}"
    pygame.display.gl_set_attribute(pygame.GL_MULTISAMPLEBUFFERS, 1)
    pygame.display.gl_set_attribute(pygame.GL_MULTISAMPLESAMPLES, 4)
    try:
        pygame.display.set_mode((W, H), pygame.DOUBLEBUF | pygame.OPENGL)
    except pygame.error:  # no multisampling available
        pygame.display.gl_set_attribute(pygame.GL_MULTISAMPLEBUFFERS, 0)
        pygame.display.gl_set_attribute(pygame.GL_MULTISAMPLESAMPLES, 0)
        pygame.display.set_mode((W, H), pygame.DOUBLEBUF | pygame.OPENGL)
    pygame.display.set_caption("Voxel Lily Bouquet")
    setup_gl(W, H)

    seed, style = 7, "mix"
    mesh = build_mesh(generate(seed, style))
    yaw, pitch, dist = 0.0, 10.0, 175.0 * SCALE
    paused, dragging = False, False
    clock = pygame.time.Clock()

    running = True
    while running:
        dt = clock.tick(60) / 1000
        for e in pygame.event.get():
            if e.type == pygame.QUIT:
                running = False
            elif e.type == pygame.KEYDOWN:
                if e.key == pygame.K_ESCAPE:
                    running = False
                elif e.key == pygame.K_SPACE:
                    paused = not paused
                elif e.key == pygame.K_r:
                    seed = random.randint(0, 10 ** 6)
                    mesh = build_mesh(generate(seed, style))
                elif e.key in (pygame.K_1, pygame.K_2, pygame.K_3, pygame.K_4):
                    style = STYLES[e.key - pygame.K_1]
                    mesh = build_mesh(generate(seed, style))
                elif e.key == pygame.K_s:
                    screenshot(W, H, f"lilies_{style}_{seed}.png")
            elif e.type == pygame.MOUSEBUTTONDOWN and e.button == 1:
                dragging = True
            elif e.type == pygame.MOUSEBUTTONUP and e.button == 1:
                dragging = False
            elif e.type == pygame.MOUSEMOTION and dragging:
                yaw += e.rel[0] * 0.5
                pitch = max(-80, min(80, pitch + e.rel[1] * 0.5))
            elif e.type == pygame.MOUSEWHEEL:
                dist = max(60 * SCALE, min(400 * SCALE, dist - e.y * 10 * SCALE))
        if not paused and not dragging:
            yaw += 20 * dt
        draw(mesh, yaw, pitch, dist)
        pygame.display.flip()
    pygame.quit()


if __name__ == "__main__":
    main()
