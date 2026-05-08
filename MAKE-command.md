Creates a file, directory, or another object or item.

#### Usage
```cmd
make [command] [options]
```

#### Options
`/?` (`/h`, `-h`, `--help`)<br>
Show help and usage information.

#### Aliases
`mk`, `create`

#### Commands
- `file`<br>
  Creates a new file.
  ##### Usage
  ```cmd
  make file <FILENAME> [options]
  ```
  ##### Arguments
  - `<FILENAME>`<br>
    The name of the file to create.
  ##### Options
  - `-b` (`--buffer-size`)<br>
    Specifies the number of bytes that should be buffered for reads and writes to the file. **[default: `4096`]**
  - `-w` (`--write-through`)<br>
    Indicates that the system should write through any intermediate cache and go directly to disk.
  - `-r` (`--random-access`)<br>
    Indicates that the file is accessed randomly. The system can use this as a hint to optimize file caching.
  - `-s` (`--sequential-scan`)<br>
    Indicates that the file is to be accessed sequentially from beginning to end. The system can use this as a hint to optimize file caching. If an application moves the file pointer for random access, optimum caching may not occur; however, correct operation is still guaranteed.
Specifying this flag can increase performance in some cases.
  - `-e` (`--encrypted`)<br>
    Indicates that a file is encrypted and can be decrypted only by using the same user account used for encryption.
  - `/?` (`/h`, `-h`, `--help`)<br>
    Show help and usage information.
  ##### Aliases
  `f`

- `directory`<br>
  Creates a new directory.
  ##### Usage
  ```cmd
  make directory <DIRNAME> [options]
  ```
  ##### Arguments
  - `<DIRNAME>`<br>
    The name of the directory to create.
  ##### Options
  <!-- we cant put this in a [!NOTE] block because it doesnt work with indentation -->
  **Note:** All options (except for `/?`) are only supported on `UNIX` systems.<br>
  - `-ox` (`--other-exec`)<br>
     Security: **Execute** permission for others.
  - `-ow` (`--other-write`)<br>
     Security: **Write** permission for others.
  - `-or` (`--other-read`)<br>
     Security: **Read** permission for others.
  - `-gx` (`--group-exec`)<br>
     Security: **Execute** permission for group.
  - `-gw` (`--group-write`)<br>
     Security: **Write** permission for group.
  - `-gr` (`--group-read`)<br>
     Security: **Read** permission for group.
  - `-ux` (`--user-exec`)<br>
     Security: **Execute** permission for owner.
  - `-uw` (`--user-write`)<br>
     Security: **Write** permission for owner.
  - `-ur` (`--user-read`)<br>
     Security: **Read** permission for owner.
  - `-sb` (`--sticky-bit`)<br>
     Security: **Sticky bit** permission.
  - `-sg` (`--set-group-permission`)<br>
     Security: **Set Group** permission.
  - `-su` (`--set-user-permission`)<br>
     Security: **Set User** permission.
  - `/?` (`/h`, `-h`, `--help`)<br>
     Show help and usage information.
  ##### Aliases
  `dir`, `d`