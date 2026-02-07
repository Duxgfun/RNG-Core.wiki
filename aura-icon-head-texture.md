# Icon PLAYER_HEAD & Skull Texture

Khuyến nghị icon 100% dùng `PLAYER_HEAD`.

```yml
icon:
  material: PLAYER_HEAD
  skull_texture: "<input>"
  lore:
    - ""
    - "Độ hiếm: 1/{rarity_n}"
    - ""
    - "&aClick để {action}"
````

## `skull_texture` nhận 4 dạng input

### 1) URL textures.minecraft.net

Ví dụ:

* `https://textures.minecraft.net/texture/<hash>`

### 2) Chỉ hash

Ví dụ:

* `28b131348f85b02983a1d...`

### 3) Base64 JSON

Ví dụ:

* `eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUv..."`

### 4) Raw JSON

Ví dụ:

```json
{"textures":{"SKIN":{"url":"https://textures.minecraft.net/texture/<hash>"}}}
```