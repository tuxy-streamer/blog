---
title: "Rendering engines aren't that hard"
description: "Explore the basics of a rendering engine and how to build one intuitively."
date: 2026-07-07T00:02:00+05:30
draft: false
categories: [Graphics, Simulation]
tags: [rendering-engine, python]
---

Animated Rotating Cube:

![Rotating Cube](../../images/mathematics/rendering-engine-rotating-cube.gif)

Animated moving Point:

![Animated Point](../../images/mathematics/rendering-engine-animated-point.gif)

> [!IMPORTANT]
> Rendering is drawing but instead of paper use computer screen.

## Stateful (Object Oriented Programming)

Repository Link: [Stateful](https://github.com/tuxy-streamer/termengine/tree/stateful)

Your typical code where variables can be updated (mutable) and state can be modified by
any function.

### Expanding the Thought

Let's first explore all the aspects of drawing. But we will also look into
dynamic drawings where your drawing can move with respect to time.

In normal drawings, things happen in floating point precision.
But on computer screen, we have limited number of pixels therefore integer grid.
And the outlines and the color fillings of the drawings can be represented by
drawing on that particular pixel.

Drawing requires these few things:

1. Canvas == World
2. Graphite (Pencil) / Ink (Pen) == Glyph
3. Drawings == Entity
   > [!NOTE]
   > The terms in the right side are terminologies used in graphics programming.

### Building Concrete Structures

#### Building the Canvas

Properties of a canvas:

- It is a big rectangle with width and height.
- It has a color which can be any color but for simplicity let it be white/transparent.
- You can look the canvas with your eyes.
- It can contain drawings.
- It should have an initial time.

Code representations:

- 2D array as rectangle.
- Variable to hold the canvas color (" " space character for transparent).
- Camera with positions to look onto canvas.
- Array to hold the list of drawings.
- Variable to hold the initial time (For dynamic drawings).

```python
class World:
    def __init__(self, width: int, height: int, glyph: str = " ") -> None:
        self.width: int = width
        self.height: int = height
        self.glyph: str = glyph
        self.cam: Position = Position(0, 0, -15)
        self.entities: list[Entity] = []
        self.prev_time: float = time.time()
```

#### Building the Drawing

Properties of a drawing:

- Numbering of the drawing to distinguish between different figures.
- Name of the drawing.
- Position of the drawing on the canvas.
- Velocity of the drawing in case of animation.
- Color of the drawing.

Code Representations:

- Variable to hold the number of the drawing.
- Variable to hold the name of the drawing.
- Position of the drawing on the canvas.
- Velocity (in different axes) of the drawing in case of animation.
- Glyph aka color of the drawing.

```python
class Entity:
    def __init__(
        self, id: int, name: str, pos: Position, vel: Position | None, glyph: str
    ) -> None:
        self.id: int = id
        self.name: str = name
        self.position: Position = pos
        self.velocity: Position | None = vel
        self.glyph: str = glyph
```

### Actions with the Above Structures

Real world actions are functions in coding.

#### Actions with Canvas

Some of the canvas features in real life that we ignore:

- Canvas should be able to draw the drawing.
- Canvas should be able to update itself with new drawing or with motion.
- Canvas should be show itself.

Code representation:

- World should be able to create entities.
- World should be able to update itself.
- World should be able to draw itself.

These are the actions that is strictly tied to the class `World`.
Therefore, we can implement methods for World.

```python
    def create_entity(
        self, name: str, pos: Position, vel: Position | None, glyph: str = "."
    ) -> None:
        id: int = len(self.entities)
        e: Entity = Entity(id, name, pos, vel, glyph)
        self.entities.append(e)

    def update(self, dt: float) -> None:
        for entity in self.entities:
            if entity.velocity:
                entity.position.x += entity.velocity.x * dt
                entity.position.y += entity.velocity.y * dt
                entity.position.z += entity.velocity.z * dt

    def draw(self) -> None:
        buffer = [[self.glyph for _ in range(self.width)] for _ in range(self.height)]
        for entity in self.entities:
            ex, ey, scale = entity.get_screen_offset(self.cam, self.width, self.height)
            if scale > 0 and 0 <= ex < self.width and 0 <= ey < self.height:
                buffer[ey][ex] = f"\033[38;5;13m{entity.glyph}\033[0m"

        frame = "\n".join("".join(row) for row in buffer)
        _ = sys.stdout.write("\033[H" + frame)
        _ = sys.stdout.flush()
```

#### Actions with Drawings (This Is What Makes 3D Possible in 2D Plane)

There is no need for actions in drawings but if you want to draw a 3D object on
a rectangle, you need to translate the `z` axis into `x` and `y` axes.

Think of x and y axes as the actual drawing coordinates on the canvas and `z`
axis is the perspective of the drawing.

Finding relative position of drawing based on the position of the camera:

$$
\begin{aligned}
x_{\text{rel}} &= x - x_{\text{camera}} \\
y_{\text{rel}} &= y - y_{\text{camera}} \\
z_{\text{rel}} &= z - z_{\text{camera}} \\
\end{aligned}
$$

Zoom level of the drawing:

$$
fov (\text{Field of View}) \\
$$

Translation of \(z\_{\text{relative}}\) into :

$$
\begin{aligned}
x_{\text{trans}} &= x_{\text{rel}} \times z_{\text{rel}} \\
y_{\text{trans}} &= y_{\text{rel}} \times z_{\text{rel}} \\
\end{aligned}
$$

> [!NOTE]
> We can't afford \(z\_{\text{rel}} = 0\) because translation value will become
> undefined.

Scaled coordinates:

$$
\begin{aligned}
x_{\text{scaled}} &= x_{\text{trans}} \cdot fov \\
y_{\text{scaled}} &= y_{\text{trans}} \cdot fov \\
\end{aligned}
$$

Finding the screen offsets because the origin is at the center of the screen:

$$
\begin{aligned}
w_{\text{offset}} &= \big\lfloor\frac{Width_{\text{screen}}}{2} \big\rfloor \\
h_{\text{offset}} &= \big\lfloor\frac{Height_{\text{screen}}}{2} \big\rfloor \\
\end{aligned}
$$

Finding the coordinates of drawing with screen offsets:

$$
\begin{aligned}
x_{\text{screen}} &= x_{\text{scaled}} + w_{\text{offset}} \\
y_{\text{screen}} &= y_{\text{scaled}} + h_{\text{offset}} \\
\end{aligned}
$$

Final formula:

$$
\begin{aligned}
x_{\text{screen}} &= \frac{x - x_{\text{cam}}}{z - z_{\text{cam}}} \cdot fov + \big\lfloor\frac{Width_{\text{screen}}}{2} \big\rfloor \\
y_{\text{screen}} &= \frac{y - y_{\text{cam}}}{z - z_{\text{cam}}} \cdot fov + \big\lfloor\frac{Heigt_{\text{screen}}}{2} \big\rfloor \\
\end{aligned}
$$

Screen position calculation is fundamental to every drawing therefore we can
make it a method. Helps to bind related functions

Code Representation:

```python
    def get_screen_offset(
        self, cam: Position, screen_w: int, screen_h: int, fov: float = 50.0
    ) -> tuple[int, int, float]:
        rx = self.position.x - cam.x
        ry = self.position.y - cam.y
        rz = self.position.z - cam.z
        if rz <= 0:
            rz = 0.1
        scale = fov / rz
        screen_x = int(rx * scale) + screen_w // 2
        screen_y = int(ry * scale) + screen_h // 2

        return (screen_x, screen_y, scale)
```

### Creating and Running Your World

Make entities in your world and print it.
But you'll encounter a problem that it stops after a single print.
You don't see your canvas for a split second and then close your eyes.
Therefore, we need to loop continuously on the canvas.
Easily achievable by an infinity loop.

There will a few unnecessary code because we are doing this directly on the
terminal.

1. Store the state of the terminal.
2. Write to STDOUT.
3. Clear STDOUT.
4. Restore the state of the terminal.

And to stop you can use `CTRL+c`

Code Representation:

```python
def main() -> None:
    world = World(width=48, height=24)
    center = Position(0, 0, 0)
    _ = sys.stdout.write("\033[?25l")
    try:
        while True:
            start_time = time.time()
            world.entities.clear()
            world.update(0.01)
            world.draw()
            elapsed = time.time() - start_time
            if elapsed < 0.05:
                time.sleep(0.05 - elapsed)
    except KeyboardInterrupt:
        pass
    finally:
        _ = sys.stdout.write("\033[?25h\n")
        _ = sys.stdout.flush()
```

## Stateless (Functional Programming)

Repository Link- [Stateless](https://github.com/tuxy-streamer/termengine)

Variables can not be updated (immutable) and state can not be modified by any function (hence pure functions).

We already have the rendering engine, a few modifications will make it
stateless.

1. Variable can only hold a single value and no modifications are allowed.
2. Tuples used to group variables and values.
3. Recursion instead of loop because loops work on mutation of variable `i`.
4. Methods are now normal functions.

Classes are replaced by Tuples:

```python
type Position = tuple[float, float, float]
type Velocity = tuple[float, float, float]
type Camera = tuple[float, float, float]
type Entity = tuple[Position, Velocity, str]
type Buffer = tuple[tuple[str, ...], ...]
type World = tuple[
    int,
    int,
    str,
    Camera,
    float,
    tuple[Entity, ...],
]
```

Initialization of classes can be replaced with simple `create_` functions:

```python
def create_world(
    width: int,
    height: int,
    glyph: str,
    cam: tuple[float, float, float],
    prev_time: float,
) -> World:
    return (width, height, glyph, cam, prev_time, ())

def create_entities_from_points(
    points: tuple[Position, ...],
    glyph: str,
    start_id: int = 0,
    idx: int = 0,
    acc: tuple[Entity, ...] = (),
) -> tuple[Entity, ...]:
    if idx >= len(points):
        return acc
    new_entity = (points[idx], (0.0, 0.0, 0.0), glyph)
    return create_entities_from_points(
        points, glyph, start_id, idx + 1, acc + (new_entity,)
    )
```

Methods of `World` are now functions with recursion:

```python
def update_world(world: World, dt: float) -> World:
    width, height, glyph, cam, prev_time, entities = world
    new_entities: tuple[Entity, ...] = tuple(
        map(
            lambda e: (
                (
                    e[0][0] + e[1][0] * dt,
                    e[0][1] + e[1][1] * dt,
                    e[0][2] + e[1][2] * dt,
                ),
                e[1],
                e[2],
            ),
            entities,
        )
    )
    return (width, height, glyph, cam, prev_time, new_entities)

def create_row(width: int, glyph: str) -> tuple[str, ...]:
    return tuple(glyph for _ in range(width))

def draw_world(world: World) -> None:
    width, height, glyph, cam, _, entities = world
    buffer: Buffer = tuple(create_row(width, glyph) for _ in range(height))
    fov = 50
    new_buffer = render_entities(entities, width, height, cam, fov, buffer)
    frame = "\n".join("".join(row) for row in new_buffer)
    _ = sys.stdout.write("\033[H" + frame)
    _ = sys.stdout.flush()

def create_entities_from_points(
    points: tuple[Position, ...],
    glyph: str,
    start_id: int = 0,
    idx: int = 0,
    acc: tuple[Entity, ...] = (),
) -> tuple[Entity, ...]:
    if idx >= len(points):
        return acc
    new_entity = (points[idx], (0.0, 0.0, 0.0), glyph)
    return create_entities_from_points(
        points, glyph, start_id, idx + 1, acc + (new_entity,)
    )
```

Methods of `Entity` are now functions with recursion:

```python
def get_screen_offset(
    cam: Position,
    screen_w: int,
    screen_h: int,
    fov: float,
    entity: Entity,
) -> tuple[int, int, float]:
    pos, _, _ = entity
    rx: float = pos[0] - cam[0]
    ry: float = pos[1] - cam[1]
    rz: float = max(0.1, pos[2] - cam[2])
    scale: float = fov / rz
    screen_x: int = int(rx * scale) + screen_w // 2
    screen_y: int = int(ry * scale) + screen_h // 2
    return (screen_x, screen_y, scale)

def update_cell(buffer: Buffer, x: int, y: int, glyph: str) -> Buffer:
    new_row = buffer[y][:x] + (glyph,) + buffer[y][x + 1:]
    return buffer[:y] + (new_row,) + buffer[y + 1:]


def render_entities(
    entities: tuple[Entity, ...],
    width: int,
    height: int,
    cam: Camera,
    fov: float,
    buffer: Buffer,
) -> Buffer:
    if not entities:
        return buffer
    head, tail = entities[0], entities[1:]
    _, _, glyph = head
    ex, ey, scale = get_screen_offset(cam, width, height, fov, head)
    colored_glyph = f"\033[38;5;13m{glyph}\033[0m"
    new_buffer = (
        update_cell(buffer, ex, ey, colored_glyph)
        if scale > 0 and 0 <= ex < width and 0 <= ey < height
        else buffer
    )
    return render_entities(tail, width, height, cam, fov, new_buffer)
```

If you remember the infinity loop in the main function then we gotta change that
loop into recursion.

```python
def main_loop(world: World) -> None:
    start_time = time.time()
    draw_world(update_world(world, 0.01))
    elapsed = time.time() - start_time
    if elapsed < 0.05:
        time.sleep(0.05 - elapsed)
    main_loop(update_world(rotated, 0.01))


def main() -> None:
    _ = sys.stdout.write("\033[?25l")
    try:
        main_loop(
            create_world(48, 24, " ", time.time()),
            (0.0, 0.0, 15.0),
            0.0,
        )
    except KeyboardInterrupt:
        pass
    finally:
        _ = sys.stdout.write("\033[?25h\n")
        _ = sys.stdout.flush()
```

## Continue at Your Own Risk (Pure Mathematics)

Look at this section at your own risk because this section shows the true
brilliance of functional programming.

The immutable variables and the pure functions gave us access to mathematics.
Each function in python here can be written in mathematical terms.

### Mathematical Definitions

```python
type Position = tuple[float, float, float]
type Velocity = tuple[float, float, float]
type Camera = tuple[float, float, float]
type Entity = tuple[Position, Velocity, str]
type Buffer = tuple[tuple[str, ...], ...]
type World = tuple[
    int,
    int,
    str,
    Camera,
    float,
    tuple[Entity, ...],
]
```

Tuple vectors:

$$
\begin{aligned}
&\vec{P} (\text{Position}) = (\text{P}_{x},\text{P}_{y},\text{P}_{z}) \in \mathbb{R}^{3} \\
&\vec{V} (\text{Velocity}) = (\text{V}_{x},\text{V}_{y},\text{V}_{z}) \in \mathbb{R}^{3} \\
&\vec{C} (\text{Camera}) = (\text{C}_{x},\text{C}_{y},\text{C}_{z}) \in \mathbb{R}^{3} \\
\end{aligned}
$$

Ink on canvas or the `glyph` on entity and world is considered as a Unicode
character or strings constituted from Unicode characters with any color.
These characters have a width, height, and color channels which can be
represented as bitmap.

$$
\begin{aligned}
\text{Glyph}_{w,h,c} &= (0,2^{b}]^{\,w \times h \times c} \\
\text{where,} \\
&w: \text{width of the glyph (pixels)} \\
&h: \text{height of the glyph (pixels)} \\
&c: \text{colour/alpha channels per pixel (rgb, rgba)} \\
\text{Buffer} = \{&\ \text{B} \ : \ \text{B} \in (\text{Glyph}_{w,h,c})^{m \times n}\} \\
\end{aligned}
$$

Definition for larger tuple structures like `Entity` and `World`:

$$
\begin{aligned}
&\text{Entity} = (\vec{P}_{e}, \vec{V}_{e}, \text{Glyph}_{w,h,c} ) \in \mathbb{R}^{3}, \mathbb{R}^{3}, (0,2^{b}]^{\,w \times h \times c} \\
&\text{World} = (\text{Width}, \text{Height}, \text{Glyph}_{w,h,c}, \vec{C}_{w}, \text{Time}_{prev}, \{\text{E}: \text{E} = (\text{E}_{1}, \text{E}_{2}, ..., \text{E}_{k} ) \}  ) \in \mathbb{Z}, \mathbb{Z}, (0,2^{b}]^{\,w \times h \times c}, \mathbb{R}^{3}, \mathbb{R}, \text{Entity}  \\
\end{aligned}
$$

![Structure Definitions](../../images/mathematics/rendering-engine-structure-definitions.png)

### Functions

Creating Entity List:

```python
def create_entities_from_points(
    points: tuple[Position, ...],
    glyph: str,
    start_id: int = 0,
    idx: int = 0,
    acc: tuple[Entity, ...] = (),
) -> tuple[Entity, ...]:
    if idx >= len(points):
        return acc
    new_entity = (points[idx], (0.0, 0.0, 0.0), glyph)
    return create_entities_from_points(
        points, glyph, start_id, idx + 1, acc + (new_entity,)
    )
```

$$
\begin{aligned}
\text{Acc}_{k+1}&=
  \begin{cases}
  &\text{E}' = \text{Acc}_{k} \oplus (\vec{p}, \vec{V} = 0, \text{Glyph}_{w,h,c}) \ &; \ 0 \lt k \leq N \ \ | \ \ \vec{p} \ \in \text{P}, \mathbb{R}^{3}, (0,2^{b}]^{\,w \times h \times c}  \\
  &\text{E} \ &; \ k = 0 \\
  \end{cases} \\
Entities &= \{ \text{E} \ : \ \text{E} = \text{Acc}_{1},\text{Acc}_{2}, ..., \text{Acc}_{k} \ ; \ 0 \leq k \lt N \} \\
\end{aligned}
$$

Accumulator is used to collect all the formed entities.

![Creating Entity List](../../images/mathematics/rendering-engine-creating-entity-list.png)

Calculating Screen Offset:

```python
def get_screen_offset(
    cam: Position,
    screen_w: int,
    screen_h: int,
    fov: float,
    entity: Entity,
) -> tuple[int, int, float]:
    pos, _, _ = entity
    rx: float = pos[0] - cam[0]
    ry: float = pos[1] - cam[1]
    rz: float = max(0.1, pos[2] - cam[2])
    scale: float = fov / rz
    screen_x: int = int(rx * scale) + screen_w // 2
    screen_y: int = int(ry * scale) + screen_h // 2
    return (screen_x, screen_y, scale)
```

Relative position of the entity:

$$
\begin{aligned}
&\text{R}_{x} = \text{P}_{x} - \text{C}_{x}  \\
&\text{R}_{y} = \text{P}_{y} - \text{C}_{y}  \\
&\text{R}_{z} =
    \begin{cases}
    0.1 \ &; \ \text{P}_{z} - \text{C}_{z} \leq 0  \\
    \text{P}_{z} - \text{C}_{z} \ &; \ otherwise  \\
    \end{cases}
\end{aligned}
$$

\(\text{R}\_{z}\) value is clamped to minimum of `0.1` because translation ratio
will be undefined.

$$
\begin{aligned}
&\text{S} (\text{Scaling factor}) = \frac{fov}{\text{R}_{z}} \\
&\text{Screen}_{x} = \text{R}_{x} \cdot \text{S} + \big\lfloor\frac{\text{Width}_{\text{screen}}}{2} \big\rfloor \\
&\text{Screen}_{y} = \text{R}_{y} \cdot \text{S} + \big\lfloor\frac{\text{Height}_{\text{screen}}}{2} \big\rfloor \\
\\
&\ \ \ \text{where,} \ \text{P}_{z} - \text{C}_{z} =
    \begin{cases}
    0.1 \ &; \ \text{P}_{z} - \text{C}_{z} \leq 0  \\
    \text{P}_{z} - \text{C}_{z} \ &; \ otherwise  \\
    \end{cases}
\\
\\
\implies
&\text{Screen}_{x} = \frac{\text{P}_{x} - \text{C}_{x}}{\text{P}_{z} - \text{C}_{z}} \cdot fov + \big\lfloor\frac{\text{Width}_{\text{screen}}}{2} \big\rfloor \\
&\text{Screen}_{y} = \frac{\text{P}_{z} - \text{C}_{y}}{\text{P}_{z} - \text{C}_{z}} \cdot fov + \big\lfloor\frac{\text{Width}_{\text{screen}}}{2} \big\rfloor \\
\\
&\ \ \ \text{where,} \ \text{P}_{z} - \text{C}_{z} =
    \begin{cases}
    0.1 \ &; \ \text{P}_{z} - \text{C}_{z} \leq 0  \\
    \text{P}_{z} - \text{C}_{z} \ &; \ otherwise  \\
    \end{cases}
\end{aligned}
$$

```python
def update_cell(buffer: Buffer, x: int, y: int, glyph: str) -> Buffer:
    new_row = buffer[y][:x] + (glyph,) + buffer[y][x + 1:]
    return buffer[:y] + (new_row,) + buffer[y + 1:]

def render_entities(
    entities: tuple[Entity, ...],
    width: int,
    height: int,
    cam: Camera,
    fov: float,
    buffer: Buffer,
) -> Buffer:
    if not entities:
        return buffer
    head, tail = entities[0], entities[1:]
    _, _, glyph = head
    ex, ey, scale = get_screen_offset(cam, width, height, fov, head)
    colored_glyph = f"\033[38;5;13m{glyph}\033[0m"
    new_buffer = (
        update_cell(buffer, ex, ey, colored_glyph)
        if scale > 0 and 0 <= ex < width and 0 <= ey < height
        else buffer
    )
    return render_entities(tail, width, height, cam, fov, new_buffer)
```

Slicing in `update_cell` function:

$$
\begin{aligned}
&\text{B}_{m, n} = \{\ \text{B} \ : \ \text{B} \in (\text{Glyph}_{w,h,c})^{m \times n}\} \ | \ m, n \in \mathbb{W} \\
\\
&\vec{r}' = \vec{r}_{y,x} \oplus (\text{Glyph}_{w,h,c}) \oplus \vec{r}_{y,x+1 ... \ n+1} \ | \ \vec{r} \in \text{B}, \ n \in \mathbb{W} \\
\\
\implies &\text{B}'_{m, n} = \text{B}_{y, n+1} \oplus \vec{r}' \oplus \text{B}'_{y+1 ... \ m, n+1} \\
\end{aligned}
$$

Equation for rendering `Entity` to `Buffer`:

$$
\begin{cases}
&\text{B}'_{m, n} = \text{B}_{y, n+1} \oplus \vec{r}' \oplus \text{B}'_{y+1 ... \ m, n+1} \ &; \ \text{S} \gt 0 \ \land \ 0 \leq \text{Width}_{\text{screen}} \lt \text{Width} \ \land \ 0 \leq \text{Height}_{\text{screen}} \lt \text{Height} \\
&\text{B} \ &; \ otherwise \\
\end{cases}
$$

![Rendering Entity List](../../images/mathematics/rendering-engine-rendering-entity-list.png)

Updating the `World` with new entities:

```python
def update_world(world: World, dt: float) -> World:
    width, height, glyph, cam, prev_time, entities = world
    new_entities: tuple[Entity, ...] = tuple(
        map(
            lambda e: (
                (
                    e[0][0] + e[1][0] * dt,
                    e[0][1] + e[1][1] * dt,
                    e[0][2] + e[1][2] * dt,
                ),
                e[1],
                e[2],
            ),
            entities,
        )
    )
    return (width, height, glyph, cam, prev_time, new_entities)

```

$$
\begin{aligned}
\text{W} &= (\text{Width}, \text{Height}, \text{Glyph}_{w,h,c}, \vec{C}_{w}, \text{Time}_{prev}, \{\text{E}: \text{E} = (\text{E}_{1}, \text{E}_{2}, ..., \text{E}_{k} ) \} ) \in \mathbb{Z}, \mathbb{Z}, (0,2^{b}]^{\,w \times h \times c}, \mathbb{R}^{3}, \mathbb{R}, \text{E}  \\
\text{W}' &= (\text{W} \oplus_{i=0}^{N-1} \{\text{E}: \text{E} = E \oplus_{j=0}^{M-1} (\vec{P}_{i,j} + \vec{V}_{i,j} \cdot \text{Time}_{i,j} - {\text{Time}_{prev}}_{i,j} )\} ) \ | \ N,M \in \mathbb{W}, \ \ \text{E}, \text{Time}_{prev}, \in \text{W} \\
\end{aligned}
$$

![Updating World](../../images/mathematics/rendering-engine-updating-world.png)

Drawing the `World` onto screen:

```python
def create_row(width: int, glyph: str) -> tuple[str, ...]:
    return tuple(glyph for _ in range(width))

def draw_world(world: World) -> None:
    width, height, glyph, cam, _, entities = world
    buffer: Buffer = tuple(create_row(width, glyph) for _ in range(height))
    fov = 50
    new_buffer = render_entities(entities, width, height, cam, fov, buffer)
    frame = "\n".join("".join(row) for row in new_buffer)
    _ = sys.stdout.write("\033[H" + frame)
    _ = sys.stdout.flush()
```

$$
\begin{aligned}
&\vec{r} = \text(G)_{i}^{width - 1} \ | \ \text{G} \in \text{Glyph}_{w,h,c}, \text{Width} \in World, i \in \mathbb{W} \\
&\text{B} = (\vec{r})_{j}^{height - 1} \ | \ \text{height} \in \text{W}, j \in \mathbb{W} \\
&\text{B}' =
  \begin{cases}
  \text{B}'_{m, n} = \text{B}_{y, n+1} \oplus \vec{r}' \oplus \text{B}'_{y+1 ... \ m, n+1} \ &; \ \text{S} \gt 0 \ \land \ 0 \leq \text{Width}_{\text{screen}} \lt \text{Width} \ \land \ 0 \leq \text{Height}_{\text{screen}} \lt \text{Height} \\
  \text{B} \ &; \ otherwise \\
  \end{cases} \\
&\text{Frame} = \bigoplus_{y=0}^{height - 1} ((\bigoplus_{x=0}^{width -1}\text{B}'_{y,x}) \oplus \ \text{"} \backslash \text{n"}) \ | \  height, width \in \text{W} \\
\end{aligned}
$$

![Frame Generation](../../images/mathematics/rendering-engine-frame-generation.png)

Finally presenting `World` to the world:

```python
def main_loop(world: World) -> None:
    start_time = time.time()
    draw_world(update_world(world, 0.01))
    elapsed = time.time() - start_time
    if elapsed < 0.05:
        time.sleep(0.05 - elapsed)
    main_loop(update_world(world, 0.01))


def main() -> None:
    _ = sys.stdout.write("\033[?25l")
    try:
        main_loop(
            create_world(48, 24, " ", time.time()),
            (0.0, 0.0, 15.0),
            0.0,
        )
    except KeyboardInterrupt:
        pass
    finally:
        _ = sys.stdout.write("\033[?25h\n")
        _ = sys.stdout.flush()
```

Starting with the `main()`:

$$
\begin{aligned}
&\text{W} = (\text{Width}, \text{Height}, \text{Glyph}_{w,h,c}, \vec{C}_{w}, \text{Time}_{prev}, \{\text{E}: \text{E} = (\text{E}_{1}, \text{E}_{2}, ..., \text{E}_{k} ) \} ) \in \mathbb{Z}, \mathbb{Z}, (0,2^{b}]^{\,w \times h \times c}, \mathbb{R}^{3}, \mathbb{R}, \text{E}  \\
&M(\text{W})=
  \begin{cases}
  \emptyset \ ; \ \top \text{KeyboardInterrupt} \\
    \begin{cases}
    \text{Time}_{wait} = 5 \ ; \ \text{Time}_{currenet} - \text{Time}_{start} \lt 0.05 \\
    \text{W}_{k+1} = (\text{W}_{k} \oplus_{i=0}^{N-1} \{\text{E}_{k}: \text{E} = E \oplus_{j=0}^{M-1} {(\vec{P}_{i,j}}_{k} + \vec{V}_{i,j} \cdot ({\text{Time}_{current}}_{k} - {\text{Time}_{prev}}_{k}))\} ) \ ; \ \bot \text{KeyboardInterrupt} \land {\text{Time}_{current}}_{k} - {\text{Time}_{start}}_{k} < 0.05 \ | \ N,M \in \mathbb{W}, \ \text{E}, \text{Time}_{prev} \in \text{W}_{k}
    \end{cases}\\
  \end{cases}\\
\end{aligned}
$$

![Main Loop](../../images/mathematics/rendering-engine-main-loop.png)

The funtion flow:
![Function Flow](../../images/mathematics/rendering-engine-function-flow.png)

The whole calculation in one shot:
![Whole Calculation](../../images/mathematics/rendering-engine-whole-calculation.png)

## Repository Links

- [Stateful](https://github.com/tuxy-streamer/termengine/tree/stateful)
- [Stateless](https://github.com/tuxy-streamer/termengine)
