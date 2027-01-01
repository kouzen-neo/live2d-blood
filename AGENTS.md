This is a Blood workspace (`workspace.blood` lists member packages).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk).

- All code is Blood: no C, no Rust, no Cubism SDK.
- `live2d` has no host access and no dependencies. Keep it that way.
- A file must be refused or work; it must never stop the program or hang. New tables get their checks in `Moc.validate`, so the rig doesn't have to look again.
- Tests use the model made in `sample`. Never commit anyone else's model.
- Compare the two painters after a change to either: `preview sample /tmp/s`, then draw the same moment with and without `gpu`.
- Keep `live2d/NOTICE`, `COPYRIGHT` and both license files with the ported code.
