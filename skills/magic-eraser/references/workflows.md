# Monipix Magic Eraser — Specialized Workflows

## 1. Watermark, Date Stamp & Overlay Text Cleanup

1. Call `upload_eraser_photo` with the attached photo or HTTPS URL.
2. Choose `removal_mode: "watermark"` or `"text"` and set `region_hint` (e.g., `bottom_right` for corner date stamps or `edges` for border logos).
3. Use `fill_fidelity: "minimal_blur"` for crisp skies/text regions or `"texture_match"` for tiled floors, brick, or foliage.

## 2. Background Crowd & Distracting Object Removal

1. Call `upload_eraser_photo` and specify `removal_mode: "people"` or `"object"` with a precise `target_description` naming position and color.
2. Default to `nano-banana-2-1`; use `nano-banana-pro` for intricate architectural backgrounds or `seedream-5-5` for lower-credit quick cleanups.
3. Pass `source_image_url` to `get_magic_eraser_status` so the Before/After comparison slider confirms every untouched region remained identical.
