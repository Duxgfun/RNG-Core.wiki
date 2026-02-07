# Ví dụ aura

## 1) Halo đơn giản (vòng trên đầu)

```yml
particles:
  1:
    particle: reddust
    color: "#FFF6A0"
    amount: 1
    size: 0.9
    height: 2
    shape: ring
    shape_params:
      radius: 0.55
      points: 22
      x: 0
      z: 0
````

## 2) Helix lửa quanh người

```yml
particles:
  1:
    particle: flame
    amount: 2
    height: 0
    shape: helix
    shape_params:
      radius: 0.8
      turns: 2
      points: 50
      x: 0
      z: 0
```

## 3) Box “khung” bao quanh

```yml
particles:
  1:
    particle: cloud
    amount: 1
    height: 0
    shape: box
    shape_params:
      width: 1.6
      depth: 1.6
      height: 2.0
      points: 36
      x: 0
      z: 0
```