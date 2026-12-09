States cover the three moments every view must handle: loading, empty and error.

- Loading: `rp-state` with `role="status"`, an `rp-spinner` and what is happening in words.
- Empty: `rp-state` saying what is missing and one action that fixes it.
- Error: `rp-state rp-state--error` with `role="alert"`. Say what happened, then what to do next.
- You provide the wording. Never show a blank view, a bare spinner or a raw error code.
