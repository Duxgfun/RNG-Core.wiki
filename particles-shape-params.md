 # Shape params

`shape_params` thay đổi theo shape. Dưới đây là “từ điển tham khảo” theo kiểu config phổ biến.

## Params chung (đa số shape dùng)
- `x`: offset theo trục X
- `z`: offset theo trục Z
- `points`: số điểm/hạt tạo hình

## `point`
- `x`
- 'z'

## `circle` / `ring`
- `radius`
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `sphere`
- `radius`
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `helix`
- `radius`
- `turns`
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `line`
- `length`
- `steps` (hoặc `points` tuỳ implement)
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `square`
- `size` (hoặc `width`)
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `box`
- `width`
- `depth`
- `height`
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `summon_circle`
- `radius`
- `scale` (nếu có)
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `wings`
- `scale`
- `width`
- `height`
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `tail`
- `length`
- `curve`
- `points`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

## `item`
- `material`
- `skull_texture`
- `scale`
- `rotate_x`
- `rotate_y`
- `rotate_z`
- `x`
- 'z'

> Nếu một param không có tác dụng trong bản của bạn, nghĩa là shape đó đang dùng bộ param khác.