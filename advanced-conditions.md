# Conditions

Conditions giúp giới hạn aura hoạt động trong bối cảnh nhất định:

- theo world
- theo biome
- theo time
- theo weather

Ví dụ:

```yml
conditions:
  worlds: ["world"]
  biomes: ["PLAINS", "MEADOW"]
  time:
    from: 13000
    to: 23000
  weather: ["CLEAR", "RAIN"]
````

Gợi ý time:

* 0 → 23999
* 0 = sáng, 13000 = đêm
