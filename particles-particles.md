# Particles (multi entries)

Một aura có thể có nhiều layer particle, đánh số theo key.

```yml
particles:
  1:
    particle: reddust
    color: "#FF00FF"
    amount: 1
    size: 0.7
    height: 0
    shape: circle
    shape_params:
      radius: 1.5
      points: 28
      x: 0
      z: 0

  2:
    particle: flame
    amount: 2
    height: 1
    shape: helix
    shape_params:
      radius: 0.7
      turns: 2
      points: 40
      x: 0
      z: 0
````

## Field thường dùng

* `particle`: tên particle (vd: `reddust`, `flame`, `cloud`…)
* `amount`: số hạt mỗi step
* `size`: kích thước (thường dùng cho `reddust`)
* `color`: `#RRGGBB` (thường dùng cho `reddust`)
* `height`: offset theo block (0 = chân, 1 = thân, 2 = đầu…)
* `shape`: kiểu shape
* `shape_params`: tham số cho shape

> `x` và `z` trong `shape_params` là offset và có thể dùng cho mọi shape (nếu bản build đã hỗ trợ).
