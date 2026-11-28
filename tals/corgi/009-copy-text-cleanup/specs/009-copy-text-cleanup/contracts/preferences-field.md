# Contract: `copy_cleanup` in the viewer preferences file

```json
{ "copy_cleanup": "with_modifier" }
```

- Values: `"on_drag"` (default), `"with_modifier"`, `"off"`.
- Absent, an unknown string, or a non-string value: read as `"on_drag"`; the rest of the file is still used.
- Older builds ignore the field (unknown keys are not rejected), so they keep today's raw copy.
- Changes are written through `preferences.update` and reach other viewers through the existing file watcher.
