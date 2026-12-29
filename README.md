---

# smiley_face.py

A Python program that draws a pink smiley face with the `turtle` module.

### How It Works

The program draws a filled pink circle with `turtle.circle(100)` for the face. Then it draws an arc with `turtle.circle(80, 120)` for the smile. Finally, a `for` loop draws two filled black circles for the eyes at x = -35 and x = 35. The turtle is hidden at the end with `turtle.hideturtle()`.

### Features

- Drawing with the `turtle` module
- Filled shapes with `begin_fill()` and `end_fill()`
- Circles and arcs with `turtle.circle()`
- Loop with `for` and `range()` for the eyes

### How to Run

```bash
python smiley_face.py
```

### Example

A window opens with a pink smiley face: a round face, a curved smile, and two black eyes.
