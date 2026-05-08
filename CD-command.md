# `CD` command
Navigates to a new working directory.<br>

#### Usage
```cmd
cd <DIR> [options]
```

#### Arguments

- `<DIR>`<br>
The directory to navigate to. This can be an absolute or relative path, but not a UNC network path. To open a UNC network path, use the [CONNECT](connect-command) command.

#### Options
- `/?` (`/h`, `-h`, `--help`)<br>
Show help and usage information.

#### Aliases
`chdir`, `changedir`

## Remarks
The `cd` command changes the working directory to the directory specified in the `<DIR>` argument.<br>

Other commands allow you to use file paths relative to this working directory. This allows you to avoid repeating full paths in those commands.<br>

The `cd` command cannot navigate to UNC paths (`\\`). To navigate to a UNC path, use the [CONNECT](connect-command) command.