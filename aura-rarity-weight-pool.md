# Cấu trúc aura cơ bản

`plugins/RNG-Core/auras/<id>.yml`

Ví dụ:

```yml
id: angel #viết thường, không dấu, không space
display-name: "&#fffb94&lAngel"

rarity:
  n: 100000

weight: 10
pool: "default"

icon:
  material: PLAYER_HEAD
  lore:
    - ""
    - "Độ hiếm: 1/{rarity_n}"
    - ""
    - "&aClick để {action}"
```