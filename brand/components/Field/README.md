A field is one labeled input with an optional hint or error.

- Structure: `rp-field` holding a `<label class="rp-field__label">`, an `rp-input`, then `rp-field__hint` or `rp-field__error`.
- You provide the label (always visible, never only a placeholder) and connect it with `for` and `id`.
- For an error, set `aria-invalid="true"` on the input and say how to fix it. The message carries the meaning; the red outline only supports it.
- Works on `<input>`, `<select>` and `<textarea>`.
