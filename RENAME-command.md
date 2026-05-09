Changes the name of a file.

#### Usage
```cmd
rename <SRC> <TARGET> [options]
```

#### Arguments
- `<SRC>`<br>
The source file to rename.

- `<TARGET>`<br>
The target name to rename to.

#### Options
> [!NOTE]
> The annotations 🪟 and 🐧 indicate that an option is only available on either Windows or Linux, respectively.

- `/U` (`--preserve-undo`, `-u`) 🪟<br>
Preserve undo information, if possible.

- `/O` (`--files-only`, `-o`) 🪟<br>
Perform the operation only on files (not on folders) if a wildcard file name (`*`) is specified.

- `/R` (`--recursive`, `-r`) 🪟<br>
Recursively operate into subdirectories.

- `/E` (`--rename-on-collision`, `-e`) 🪟<br>
Give the file being operated on a new name in a rename operation if a file with the target name already exists at the destination.

- `-v` (`--overwrite`, `/V`) 🐧<br>
Overwrite the file if it already exists at the destination.

- `/?` (`/h`, `-h`, `--help`)<br>
Show help and usage information.

#### Aliases
`ren`, `rn`