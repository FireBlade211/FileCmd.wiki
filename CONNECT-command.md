Connects to a UNC network path.

#### Usage
```cmd
connect <UNC> [options]
```

#### Arguments
- `<UNC>`<br>
The UNC path to connect to.

#### Options
- `/?` (`/h`, `-h`, `--help`)<br>
Show help and usage information.

#### Aliases
`netconnect`, `nc`, `con`, `networkconnect`

## Remarks
The `CONNECT` command initiates a connection to the network share at the UNC path specified in the `<UNC>` argument.

To navigate to a path within the network share after using the `CONNECT` command, use the [CD](CD-command) command. To disconnect from the network share, use the [CD](CD-command) command to navigate back to a local working directory, such as `C:\` (Windows) or `/` (Linux).