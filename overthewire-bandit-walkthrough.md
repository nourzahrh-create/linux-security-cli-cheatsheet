# OverTheWire Bandit — Walkthrough & Study Notes

> **Security & Ethics Note:** No level passwords, private keys, or flags are included in this repository. Each section documents the core concept, objective, relevant commands, syntax breakdown, and step-by-step methodology strictly for study and reference.

---

## About OverTheWire Bandit & Why It Matters

### Why This Platform Is Valuable
**OverTheWire Bandit** is a hands-on, terminal-based wargame that builds practical Linux command-line fluency and security fundamentals through live problem-solving rather than passive reading. Each level places you on a real Linux host with a specific constraint or challenge that requires methodical inspection and troubleshooting.

### What It Teaches You
- **Real CLI Fluency:** Navigating directories, handling unusual filenames, checking permissions, searching filesystems, filtering text streams, and comparing outputs.
- **Security Mindset & Troubleshooting:** Understanding how misconfigurations, permissions, restricted shells, scheduled tasks, and version control history affect system security.
- **Foundation for Cloud Security Engineering:** Cloud servers, containers, and automation pipelines rely heavily on Linux CLI fluency, SSH/TLS troubleshooting, and log/script inspection.

### Skill Map Across Levels

| Level Range | Core Focus Areas | Key Tools & Concepts |
| :--- | :--- | :--- |
| **Levels 0 – 5** | SSH basics, unusual filenames, hidden files, file inspection | `ssh`, `ls`, `cat`, `cd`, `file`, quoting & escaping |
| **Levels 5 – 12** | Filesystem search, text filtering, encodings, nested archives | `find`, `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `xxd`, `gzip`, `bzip2`, `tar` |
| **Levels 13 – 17** | SSH key authentication, TCP networking, SSL/TLS, port scanning, diffs | `ssh -i`, `chmod`, `nc`, `openssl`, `nmap`, `diff` |
| **Levels 18 – 26** | Remote SSH execution, SUID binaries, cron jobs, PIN automation, shell escapes | `suconnect`, `/etc/cron.d`, `md5sum`, `awk`, `more`/`vim` escape |
| **Levels 27 – 31** | Git security auditing (history, branches, tags, hooks, `.gitignore`) | `git clone`, `git log`, `git branch`, `git tag`, `git show`, `git push` |
| **Levels 32 – 33** | Restricted shell bypass & series completion | `$0` shell expansion, methodology wrap-up |

---

## Level 0

### 1. Core Idea of the Level
This is the entry point to the Bandit wargame. Before solving any challenges on the server, you must establish an encrypted remote terminal session to the Bandit host using **SSH (Secure Shell)** on a custom port (`2220`).

### 2. Objective
- Connect to the OverTheWire Bandit server via SSH as user `bandit0` on port `2220` using the initial credentials published on the official Level 0 page.

### 3. Useful Commands
- `ssh`

### 4. Detailed Breakdown of Commands & Syntax
- `ssh` (Secure Shell): Establishes an encrypted remote login session to another machine.
  - `bandit0@bandit.labs.overthewire.org`: Specifies the target username (`bandit0`) and remote server hostname.
  - `-p 2220`: Specifies the non-standard SSH port (`2220` instead of the default port `22`).

### 5. Step-by-Step Application
1. Connect to the Bandit server via SSH:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

2. Accept the host key fingerprint if prompted (`yes`), then enter the initial `bandit0` password.

---

## Level 0 → Level 1

### 1. Core Idea of the Level
After connecting as `bandit0`, you land in the user's home directory. The password for `bandit1` is stored in a standard plain-text file named `readme` located directly inside the home directory.

### 2. Objective
- List the files in `bandit0`'s home directory, locate `readme`, and read its contents cleanly.

### 3. Useful Commands
- `ls` (or `ls -la`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `ls` (list): Lists files and directories in the target path (the current working directory by default).
  - `-l`: Displays detailed long-format metadata (permissions, owner, group, size, modification time).
  - `-a`: Includes hidden files starting with a dot (`.`).
- `cat` (concatenate): Reads one or more files sequentially and prints their contents to standard output (`stdout`).

### 5. Step-by-Step Application
1. List the directory contents to confirm `readme` is present:

```bash
ls -la
```

2. Read the contents of `readme`:

```bash
cat readme
```

---

## Level 1 → Level 2

### 1. Core Idea of the Level
Inside the `bandit1` home directory, the password for `bandit2` is stored in a file literally named `-` (a single dash). In Linux CLI utilities, a standalone `-` carries special meaning—commonly representing standard input (`stdin`), standard output (`stdout`), or the start of a command flag.

### 2. Objective
- Read a file named `-` safely without causing `cat` to hang waiting for keyboard input.
- Pass `-` explicitly as a file path rather than a flag or `stdin` indicator.

### 3. Useful Commands
- `ls -la`
- `cat` (with relative path `./-` or input redirection `<`)

### 4. Detailed Breakdown of Commands & Syntax
- `cat ./-`: Prefixing the filename with `./` (current directory + path separator) forces `cat` to interpret `-` as a literal file path rather than `stdin`.
- `cat < -`: Uses shell input redirection (`<`) so the shell opens the file `-` and feeds its contents into `cat`'s standard input (`stdin`).

### 5. Step-by-Step Application
1. Verify the file exists in the current directory:

```bash
ls -la
```

2. Read the file using its relative path:

```bash
cat ./-
```

3. *(Alternative)* Read it using input redirection (if you accidentally run bare `cat -` and it hangs, press `Ctrl + C` to cancel):

```bash
cat < -
```

---

## Level 2 → Level 3

### 1. Core Idea of the Level
Inside the `bandit2` home directory, the password for `bandit3` is stored in a file whose name contains **spaces** (and in newer Bandit builds, leading dashes as well, such as `--spaces in this filename--`). Because the Linux shell treats spaces as argument separators and leading dashes as command flags, referencing the filename unquoted or without `./` causes parsing errors.

### 2. Objective
- Read a file whose name contains spaces (and optional leading dashes) without the shell splitting the name into multiple arguments or misreading dashes as options.
- Practice quoting, backslash escaping, and `./` path prefixing.

### 3. Useful Commands
- `ls -la`
- `cat` (with quotes, backslash escaping, or `./` prefix)

### 4. Detailed Breakdown of Commands & Syntax
- Double quotes (`"..."`): Groups the entire string as a single argument, preserving spaces while still allowing variable expansion.
- Single quotes (`'...'`): Treats every character inside literally as plain text without expanding variables or special characters.
- Backslash escaping (`\ `): Escapes an individual space so the shell treats it as part of the filename instead of a word separator.
- Relative path prefix (`./`) or end-of-options marker (`--`): Prevents filenames starting with `-` from being interpreted as command options.

### 5. Step-by-Step Application
1. List the directory to check the exact filename:

```bash
ls -la
```

2. Read the file safely using `./` and quotes (adjust to match the exact filename shown by `ls -la`):

```bash
cat "./--spaces in this filename--"
```

3. *(Alternative)* Use the `--` end-of-options marker or backslash escaping:

```bash
cat -- "--spaces in this filename--"
cat ./--spaces\ in\ this\ filename--
```

---

## Level 3 → Level 4

### 1. Core Idea of the Level
Inside the `bandit3` home directory, the password for `bandit4` is stored inside a **hidden file** located within a subdirectory named `inhere`. In Linux, filenames starting with a leading dot (`.`) are hidden by default when running a plain `ls`.

### 2. Objective
- Navigate into the `inhere` directory, reveal hidden dot-files, and read the hidden file containing the `bandit4` password.

### 3. Useful Commands
- `cd`
- `ls -la` (or `ls -a`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `cd inhere`: Changes the shell's current working directory into `inhere`.
- `ls -la`: Lists all files, including hidden entries starting with `.`, along with permissions, ownership, and size.
- `cat <hidden_filename>`: Reads the hidden file and outputs its contents to `stdout` (remembering to include the leading dot(s) in the filename).

### 5. Step-by-Step Application
1. Move into `inhere` and list all entries including hidden files:

```bash
cd inhere
ls -la
```

2. Read the hidden file discovered in the listing:

```bash
cat ./<hidden_filename>
```

---

## Level 4 → Level 5

### 1. Core Idea of the Level
Inside the `bandit4` home directory, the `inhere` directory contains multiple files (such as `-file00` through `-file09`), and only one contains **human-readable text** holding the `bandit5` password—the rest contain raw binary or non-printable data. Blindly running `cat` on binary files clutters or disrupts the terminal.

### 2. Objective
- Inspect all files inside `inhere` efficiently to identify the single human-readable text file.
- Read the identified file cleanly while handling leading dashes in filenames safely.

### 3. Useful Commands
- `cd`
- `file` (with `./*`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `file`: Determines a file's actual type by inspecting its contents and magic bytes rather than relying on its name or extension (distinguishing `ASCII text` from `data` or binary formats).
- `./*`: Wildcard glob matching every non-hidden entry in the current directory while prefixing `./` so filenames beginning with `-` are never misinterpreted as flags.
- `cat`: Displays the contents of the chosen text file to `stdout`.

### 5. Step-by-Step Application
1. Move into `inhere` and check the type of every file inside:

```bash
cd inhere
file ./*
```

2. Identify the file reported as `ASCII text` (or `UTF-8 text`) and read it:

```bash
cat ./<human_readable_file>
```

---

## Level 5 → Level 6

### 1. Core Idea of the Level
Inside the `bandit5` home directory, the password for `bandit6` is buried somewhere inside a nested directory tree under `inhere`. Rather than searching folders manually, you are given exact metadata criteria: **human-readable**, **1033 bytes in size**, and **not executable**. Using `find` lets you query the hierarchy precisely in one command.

### 2. Objective
- Locate the single file matching the exact size, readability, and non-executable properties anywhere under `inhere`.
- Suppress permission noise cleanly and read the matching file.

### 3. Useful Commands
- `find` (`-type f`, `-size`, `-readable`, `! -executable`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `find inhere`: Recursively searches the `inhere` directory tree.
  - `-type f`: Restricts results to regular files (excluding directories and symlinks).
  - `-size 1033c`: Matches files with an exact size of `1033` bytes (`c` = bytes in GNU `find`).
  - `-readable`: Matches files readable by the current user.
  - `! -executable`: Negates (`!`) the executable check to match only non-executable files.
- `2>/dev/null`: Redirects file descriptor `2` (standard error, `stderr`) to `/dev/null` to hide `Permission denied` noise.

### 5. Step-by-Step Application
1. Search inside `inhere` using the exact criteria:

```bash
find inhere -type f -size 1033c -readable ! -executable 2>/dev/null
```

2. Verify the file type if desired, then read the matching file:

```bash
cat <path_found>
```

---

## Level 6 → Level 7

### 1. Core Idea of the Level
Logged in as `bandit6`, the password for `bandit7` is no longer inside your home directory—it is stored **somewhere on the entire server filesystem** with specific attributes: owned by user `bandit7`, owned by group `bandit6`, and `33` bytes in size. Searching from `/` generates numerous permission errors on restricted system paths unless `stderr` is redirected.

### 2. Objective
- Search the entire Linux filesystem (`/`) by user owner, group owner, and exact byte size while suppressing permission errors.
- Read the resulting file to obtain the `bandit7` password.

### 3. Useful Commands
- `find` (`/`, `-type f`, `-user`, `-group`, `-size`)
- `2>/dev/null`
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `find /`: Starts a recursive search from the root directory (`/`) across the entire filesystem.
  - `-type f`: Matches regular files only.
  - `-user bandit7`: Matches files owned by user `bandit7`.
  - `-group bandit6`: Matches files belonging to group `bandit6`.
  - `-size 33c`: Matches files whose exact size is `33` bytes.
- `2>/dev/null`: Discards `stderr` output so unreadable system directories do not flood the terminal.

### 5. Step-by-Step Application
1. Run the filesystem-wide search with ownership and size filters:

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

2. Read the discovered file:

```bash
cat <path_found>
```

---

## Level 7 → Level 8

### 1. Core Idea of the Level
Logged in as `bandit7`, the password for `bandit8` is inside a large text file (`data.txt` in the home directory) right next to the keyword `millionth`. Scanning thousands of lines manually is impractical, so pattern-based filtering with `grep` extracts the exact line immediately.

### 2. Objective
- Filter `data.txt` for the line containing the keyword `millionth` to locate the `bandit8` password.

### 3. Useful Commands
- `ls -la`
- `grep`

### 4. Detailed Breakdown of Commands & Syntax
- `ls -la`: Confirms `data.txt` exists in the current directory and shows its size.
- `grep "millionth" data.txt`: Scans every line of `data.txt` and prints only lines matching the string `millionth` to `stdout`.

### 5. Step-by-Step Application
1. Confirm `data.txt` is present:

```bash
ls -la
```

2. Search for the target keyword inside `data.txt`:

```bash
grep "millionth" data.txt
```

---

## Level 8 → Level 9

### 1. Core Idea of the Level
Logged in as `bandit8`, the password for `bandit9` is stored inside `data.txt` as the **only line that occurs once**, while every other line is duplicated multiple times throughout the file. Because `uniq` only detects *adjacent* duplicates, lines must be sorted first before filtering for unique entries.

### 2. Objective
- Sort `data.txt` and isolate the single non-repeated line containing the `bandit9` password.
- Practice chaining text-processing commands with pipes (`|`).

### 3. Useful Commands
- `sort`
- `uniq -u` (or `uniq -c`)
- Pipe `|`

### 4. Detailed Breakdown of Commands & Syntax
- `sort`: Sorts lines from a file or `stdin` lexicographically so identical lines sit next to each other.
- `|` (pipe): Sends the `stdout` of the command on the left directly into the `stdin` of the command on the right without temporary files.
- `uniq`: Filters adjacent repeated lines from sorted input.
  - `-u` (`--unique`): Outputs only lines that appear exactly **once**.
  - `-c` (`--count`): Prefixes each line with its occurrence count.

### 5. Step-by-Step Application
1. Sort the lines and print only the unique line:

```bash
sort data.txt | uniq -u
```

2. *(Alternative)* Display counts alongside lines to verify uniqueness:

```bash
sort data.txt | uniq -c | sort -n
```

---

## Level 9 → Level 10

### 1. Core Idea of the Level
Logged in as `bandit9`, the password for `bandit10` is hidden inside `data.txt` alongside binary and non-printable bytes. It appears as one of the few **human-readable strings**, preceded by several `=` characters. Extracting printable strings first avoids terminal corruption and makes filtering effortless.

### 2. Objective
- Extract human-readable strings from `data.txt` and filter for entries preceded by `=` signs to find the `bandit10` password.

### 3. Useful Commands
- `strings`
- `grep`
- Pipe `|`

### 4. Detailed Breakdown of Commands & Syntax
- `strings`: Scans binary or mixed files and prints sequences of printable characters (4 or more consecutive printable characters by default).
- `grep "=="`: Filters the extracted strings to show only lines containing multiple `=` characters.

### 5. Step-by-Step Application
1. Extract printable strings from `data.txt` and filter for lines containing `==`:

```bash
strings data.txt | grep "=="
```

2. *(Optional)* Inspect all printable strings in the file for additional context:

```bash
strings data.txt
```

---

## Level 10 → Level 11

### 1. Core Idea of the Level
Logged in as `bandit10`, the password for `bandit11` is stored inside `data.txt` encoded in **Base64**. Base64 is a data encoding scheme (not encryption) that represents binary or text data using a 64-character ASCII set, often padded with `=` characters at the end.

### 2. Objective
- Decode the Base64 string in `data.txt` to recover the plain-text `bandit11` password.
- Reinforce the distinction between encoding (reversible without a secret key) and cryptographic encryption.

### 3. Useful Commands
- `base64 -d`
- `cat` (optional, when piping)

### 4. Detailed Breakdown of Commands & Syntax
- `base64`: Encodes or decodes Base64 data.
  - `-d` (`--decode`): Decodes Base64-formatted input back to its original plain text or binary form.

### 5. Step-by-Step Application
1. Decode `data.txt` directly using `base64 -d`:

```bash
base64 -d data.txt
```

2. *(Alternative)* Pipe the file contents into `base64 -d`:

```bash
cat data.txt | base64 -d
```

---

## Level 11 → Level 12

### 1. Core Idea of the Level
Logged in as `bandit11`, the password for `bandit12` is stored in `data.txt`, where all Latin letters (`A–Z` and `a–z`) have been rotated by **13 positions** (**ROT13**), while digits and punctuation remain unchanged. Because the English alphabet has 26 letters, ROT13 is symmetric—applying it again restores the original text.

### 2. Objective
- Reverse the ROT13 letter shift in `data.txt` using `tr` to reveal the `bandit12` password.

### 3. Useful Commands
- `cat`
- `tr`
- Pipe `|`

### 4. Detailed Breakdown of Commands & Syntax
- `tr` (translate): Reads from `stdin` and replaces characters in the first set with the corresponding characters in the second set:
  - `'A-Za-z'`: Source set covering all uppercase (`A`–`Z`) and lowercase (`a`–`z`) letters.
  - `'N-ZA-Mn-za-m'`: Destination set shifted by 13 positions (`A`↔`N`, `B`↔`O`, ..., `a`↔`n`), restoring the original text cleanly.

### 5. Step-by-Step Application
1. Read `data.txt` and apply the ROT13 translation via `tr`:

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

---

## Level 12 → Level 13

### 1. Core Idea of the Level
Logged in as `bandit12`, the password for `bandit13` is inside `data.txt`, which is a **hex dump** (`xxd` format) of a file that has been **repeatedly compressed** across multiple formats (`gzip`, `bzip2`, and `tar`). Because the home directory is read-only, all extraction work should be performed inside a temporary directory under `/tmp`.

### 2. Objective
- Convert the hex dump back to raw binary, inspect each layer's true format using `file`, and decompress/extract iteratively until plain ASCII text is reached.
- Clean up the temporary workspace afterward.

### 3. Useful Commands
- `mktemp -d` and `cd`
- `xxd -r`
- `file`
- `mv`, `gzip -d` (or `zcat`), `bzip2 -d` (or `bzcat`), and `tar -xf`

### 4. Detailed Breakdown of Commands & Syntax
- `mktemp -d`: Creates a unique temporary directory under `/tmp` with safe permissions.
- `xxd -r`: Reverses (`-r`) a hexadecimal dump back into raw binary data.
- `file`: Inspects file headers/magic bytes to determine the exact compression or archive type (`gzip`, `bzip2`, `POSIX tar archive`, or `ASCII text`).
- `gzip -d <file.gz>`: Decompresses gzip data (note: `gzip -d` expects a `.gz` suffix, so rename with `mv` first or use `zcat`).
- `bzip2 -d <file.bz2>`: Decompresses bzip2 data (`bzcat` works without renaming).
- `tar -xf <file.tar>`: Extracts (`-x`) files from the specified archive (`-f`).

### 5. Step-by-Step Application
1. Create a temporary directory under `/tmp` and move into it:

```bash
cd "$(mktemp -d)"
```

2. Reverse the hex dump from `~/data.txt` into a binary file:

```bash
xxd -r ~/data.txt > data.bin
```

3. Repeatedly check the file type and decompress/extract according to what `file` reports until `ASCII text` is reached:

```bash
file data.bin

# If gzip compressed data:
mv data.bin data.gz && gzip -d data.gz

# If bzip2 compressed data:
mv data data.bz2 && bzip2 -d data.bz2

# If POSIX tar archive:
tar -xf data
```

4. Read the final extracted plain-text file and clean up your temporary folder:

```bash
cat <final_extracted_file>
cd ~ && rm -rf /tmp/<your_temp_dir>
```

---

## Level 13 → Level 14

### 1. Core Idea of the Level
Logged in as `bandit13`, the password for `bandit14` is stored in `/etc/bandit_pass/bandit14` and is readable only by user `bandit14`. Instead of a plain-text password, `bandit13`'s home directory contains an **SSH private key** (`sshkey.private`) that authenticates you directly as `bandit14` on `localhost`.

### 2. Objective
- Use the provided private SSH key to log in to `bandit14@localhost` on port `2220`.
- Read `/etc/bandit_pass/bandit14` once authenticated as `bandit14`.

### 3. Useful Commands
- `ls -la`
- `ssh -i <private_key> bandit14@localhost -p 2220`
- `chmod 600` (if copying the key to `/tmp` first)
- `cat /etc/bandit_pass/bandit14`

### 4. Detailed Breakdown of Commands & Syntax
- `ssh -i <key_file>`: Authenticates using the specified private identity file instead of a password.
- `bandit14@localhost -p 2220`: Connects to user `bandit14` on the local server (`localhost`) over port `2220`.
- `chmod 600 <key_file>`: Restricts key permissions to owner read/write only (`rw-------`), which SSH enforces before accepting a private key.

### 5. Step-by-Step Application
1. Confirm the private key file exists in the home directory:

```bash
ls -la
```

2. Connect as `bandit14` using the private key:

```bash
ssh -i sshkey.private bandit14@localhost -p 2220
```

3. Once logged in as `bandit14`, read the password file for `bandit14` (needed for the next level):

```bash
cat /etc/bandit_pass/bandit14
```

---

## Level 14 → Level 15

### 1. Core Idea of the Level
Logged in as `bandit14`, the password for `bandit15` is obtained by submitting the current level's password (`bandit14`) to a local TCP service listening on **port `30000`** on `localhost`. Interacting directly with raw TCP ports from the CLI is a core networking and security debugging skill.

### 2. Objective
- Open a TCP connection to `localhost` on port `30000`, submit the `bandit14` password, and capture the `bandit15` password returned by the service.

### 3. Useful Commands
- `nc` (`netcat`)

### 4. Detailed Breakdown of Commands & Syntax
- `nc localhost 30000`: Opens a raw TCP socket to the local loopback interface (`localhost` / `127.0.0.1`) on port `30000`. Data sent via `stdin` is transmitted to the service, and responses appear on `stdout`.

### 5. Step-by-Step Application
1. Connect to `localhost` on port `30000` (or pipe the password directly):

```bash
nc localhost 30000
```

2. Paste the `bandit14` password and press `Enter` to receive the `bandit15` password, then exit (`Ctrl + C` or `Ctrl + D`).

---

## Level 15 → Level 16

### 1. Core Idea of the Level
Logged in as `bandit15`, the service listening on **port `30001`** on `localhost` requires **SSL/TLS encryption** rather than plain-text TCP. Using `openssl s_client` (or `ncat --ssl`) negotiates the TLS handshake before transmitting the current password.

### 2. Objective
- Connect to `localhost:30001` over SSL/TLS, submit the `bandit15` password, and retrieve the `bandit16` password.

### 3. Useful Commands
- `openssl s_client`
- `ncat --ssl` (alternative if installed)

### 4. Detailed Breakdown of Commands & Syntax
- `openssl s_client`: Built-in OpenSSL utility acting as a generic SSL/TLS client for testing encrypted endpoints.
  - `-connect localhost:30001`: Targets host `localhost` on TCP port `30001`.
  - `-quiet`: Suppresses verbose certificate chain and session output so only the service interaction is shown.
  - `-ign_eof`: Prevents `openssl` from closing the connection immediately upon `EOF` when piping input.

### 5. Step-by-Step Application
1. Establish an SSL/TLS connection to `localhost:30001`:

```bash
openssl s_client -connect localhost:30001 -quiet
```

2. Enter the `bandit15` password and press `Enter` to receive the `bandit16` password, then disconnect (`Ctrl + C` or `Ctrl + D`).

---

## Level 16 → Level 17

### 1. Core Idea of the Level
Logged in as `bandit16`, the credentials for `bandit17` can be retrieved by submitting the `bandit16` password to a specific SSL/TLS-enabled port on `localhost` within the range **31000–32000**. Unlike previous levels, the matching service returns an **SSH private key** for `bandit17` instead of a plain-text password.

### 2. Objective
- Scan `localhost` ports `31000–32000` to identify open services and pinpoint which one speaks SSL/TLS.
- Submit the `bandit16` password over SSL/TLS, save the returned SSH private key in `/tmp` with strict permissions (`600`), and log in as `bandit17`.

### 3. Useful Commands
- `nmap` (`-p`, `-sV`)
- `openssl s_client`
- `mktemp -d`, `chmod 600`, and `ssh -i`

### 4. Detailed Breakdown of Commands & Syntax
- `nmap -p 31000-32000 -sV localhost`: Scans TCP ports `31000` through `32000` on `localhost` (`-p`) and probes open ports for service/version detection (`-sV`) to distinguish SSL/TLS services from plain echo services.
- `openssl s_client -connect localhost:<port> -quiet`: Connects to the identified SSL/TLS port to submit the `bandit16` password.
- `chmod 600 <key_file>`: Enforces owner-only read/write permissions required by `ssh`.

### 5. Step-by-Step Application
1. Scan the target port range on `localhost` to detect open SSL/TLS ports:

```bash
nmap -p 31000-32000 -sV localhost
```

2. Connect over SSL/TLS to the matching port and submit the `bandit16` password:

```bash
openssl s_client -connect localhost:<ssl_port> -quiet
```

3. Save the returned private key in a temporary directory, lock down its permissions, and connect as `bandit17`:

```bash
cd "$(mktemp -d)"
# Save the private key block into a file named id_bandit17
chmod 600 id_bandit17
ssh -i id_bandit17 bandit17@localhost -p 2220
```

---

## Level 17 → Level 18

### 1. Core Idea of the Level
Logged in as `bandit17`, the home directory contains two nearly identical files: `passwords.old` and `passwords.new`. The password for `bandit18` is the single line that changed between the two snapshots. Comparing files line by line is a staple skill in configuration auditing and drift detection.

### 2. Objective
- Compare `passwords.old` and `passwords.new` to identify the exact modified line representing the `bandit18` password.

### 3. Useful Commands
- `ls -la`
- `diff`

### 4. Detailed Breakdown of Commands & Syntax
- `diff passwords.old passwords.new`: Compares two files line by line and outputs only the differences.
  - Lines prefixed with `<` exist in the first file (`passwords.old`).
  - Lines prefixed with `>` exist in the second file (`passwords.new` — the updated password).

### 5. Step-by-Step Application
1. Confirm both files are present:

```bash
ls -la
```

2. Compare the two files to extract the changed line:

```bash
diff passwords.old passwords.new
```

---

## Level 18 → Level 19

### 1. Core Idea of the Level
Logged in as `bandit18`, the password for `bandit19` is inside `readme` in the home directory, but `.bashrc` has been modified to immediately log you out whenever you open an interactive SSH session. Passing a command directly to `ssh` executes it remotely in a non-interactive context, bypassing `.bashrc` logout logic.

### 2. Objective
- Read `readme` in `bandit18`'s home directory without getting kicked out by the interactive login shell.

### 3. Useful Commands
- `ssh <user>@<host> -p <port> <remote_command>`

### 4. Detailed Breakdown of Commands & Syntax
- `ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme`: Appending `cat readme` instructs SSH to execute that single command on the remote host, stream its output back to your local terminal, and exit cleanly without starting an interactive shell that triggers `.bashrc`.

### 5. Step-by-Step Application
1. Execute `cat readme` directly over SSH as `bandit18`:

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

---

## Level 19 → Level 20

### 1. Core Idea of the Level
Logged in as `bandit19`, the home directory contains a **setuid (SUID) binary** (`bandit20-do`) owned by `bandit20`. When executed, a SUID binary runs with the **effective user ID (EUID)** of its file owner (`bandit20`) rather than the invoking user (`bandit19`), allowing it to execute a supplied command with `bandit20`'s file access rights.

### 2. Objective
- Inspect the SUID permissions on `bandit20-do` and use it to read `/etc/bandit_pass/bandit20`.

### 3. Useful Commands
- `ls -la`
- `./bandit20-do <command>`

### 4. Detailed Breakdown of Commands & Syntax
- `ls -la`: Displays permissions; an `s` in the owner's execute bit (e.g., `-rwsr-x---`) confirms the SUID bit is set.
- `./bandit20-do <command>`: Runs the binary in the current directory and executes `<command>` under `bandit20`'s effective privileges.

### 5. Step-by-Step Application
1. Inspect the binary and its SUID permissions:

```bash
ls -la
```

2. Run it without arguments to verify usage, then read the `bandit20` password file:

```bash
./bandit20-do
./bandit20-do cat /etc/bandit_pass/bandit20
```

---

## Level 20 → Level 21

### 1. Core Idea of the Level
Logged in as `bandit20`, the home directory contains a setuid binary named `suconnect` that connects to `localhost` on a TCP port you specify, reads one line from the listener, compares it against `bandit20`'s password, and—if valid—sends back the password for `bandit21`. Solving this requires starting a local netcat listener in the background to serve the current password before invoking `suconnect`.

### 2. Objective
- Run a background TCP listener on an available local port that transmits the `bandit20` password upon connection.
- Execute `./suconnect <port>` to complete the handshake and receive the `bandit21` password.

### 3. Useful Commands
- `nc -l -p <port>`
- Background job operator `&`, `jobs`, `fg`
- `./suconnect <port>`

### 4. Detailed Breakdown of Commands & Syntax
- `nc -l -p <port>`: Starts `netcat` in listen mode (`-l`) on local TCP port `<port>` (`-p`).
- `&`: Runs the preceding command/pipeline in the background so your terminal prompt returns immediately for the next command.
- `./suconnect <port>`: Instructs the setuid binary to connect to `localhost:<port>`, verify the received password, and return the `bandit21` password.

### 5. Step-by-Step Application
1. Start a background netcat listener on a free port (e.g., `4444`) configured to send the `bandit20` password:

```bash
echo "<bandit20_password>" | nc -l -p 4444 &
```

2. Run `suconnect` targeting that same port:

```bash
./suconnect 4444
```

3. Verify no lingering background jobs remain (press `Ctrl + C` after `fg` if needed):

```bash
jobs
```

---

## Level 21 → Level 22

### 1. Core Idea of the Level
Logged in as `bandit21`, a scheduled **cron job** runs automatically at regular intervals on the system. Reviewing system cron definitions in `/etc/cron.d/` and tracing the scripts they execute is a fundamental Linux auditing and privilege-review technique.

### 2. Objective
- Inspect `/etc/cron.d/` to locate the cron configuration for `bandit22`, read the referenced shell script, and retrieve the `bandit22` password from its target output file.

### 3. Useful Commands
- `ls -la /etc/cron.d/`
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `/etc/cron.d/`: System directory holding modular cron job definitions specifying schedules, execution users, and commands/scripts.
- `cat <path>`: Displays the cron configuration, referenced script, and final destination file so you can trace the full data flow.

### 5. Step-by-Step Application
1. List the cron job files in `/etc/cron.d/`:

```bash
ls -la /etc/cron.d/
```

2. Read the `bandit22` cron entry and the script it invokes:

```bash
cat /etc/cron.d/cronjob_bandit22
cat <script_path_from_cron>
```

3. Read the output file path revealed inside the script:

```bash
cat <target_file_path>
```

---

## Level 22 → Level 23

### 1. Core Idea of the Level
Logged in as `bandit22`, another scheduled cron job (`cronjob_bandit23`) executes a script that dynamically generates the output filename in `/tmp/` by computing an **MD5 hash** of a string containing the target username (such as `"I am user $myname"`). Reading the script lets you reproduce the exact hash for `bandit23` instead of guessing.

### 2. Objective
- Inspect `/etc/cron.d/cronjob_bandit23` and its associated script to see how the target filename is derived.
- Reproduce the MD5 hash for `bandit23` and read the resulting file in `/tmp/`.

### 3. Useful Commands
- `cat`
- `echo`, `md5sum`, `cut` / `awk`, and pipe `|`

### 4. Detailed Breakdown of Commands & Syntax
- `echo "<string>"`: Prints the exact string expected by the script (including the trailing newline if the script uses standard `echo`).
- `md5sum`: Computes the 128-bit MD5 digest of its `stdin`.
- `cut -d ' ' -f 1` (or `awk '{print $1}'`): Extracts only the hexadecimal hash field from `md5sum`'s output.

### 5. Step-by-Step Application
1. Inspect the cron definition and referenced script:

```bash
cat /etc/cron.d/cronjob_bandit23
cat <script_path_from_cron>
```

2. Compute the hash using `bandit23` in place of `$myname`:

```bash
echo "I am user bandit23" | md5sum | cut -d ' ' -f 1
```

3. Read the corresponding file inside `/tmp/`:

```bash
cat /tmp/<computed_hash>
```

---

## Level 23 → Level 24

### 1. Core Idea of the Level
Logged in as `bandit23`, a scheduled cron job (`cronjob_bandit24`) runs periodically as `bandit24`, executes every script placed inside a monitored spool directory (such as `/var/spool/bandit24/foo`), and then deletes them. In security assessments, privileged workers executing user-writable scripts demonstrate how improper isolation enables privilege escalation.

### 2. Objective
- Inspect `/etc/cron.d/cronjob_bandit24` and its script to identify the monitored spool directory and execution rules.
- Place an executable script in the spool directory that copies `/etc/bandit_pass/bandit24` into a world-writable temporary folder under `/tmp`, wait for cron to execute it, and read the output.

### 3. Useful Commands
- `cat`
- `mkdir`, `chmod`, `cp`

### 4. Detailed Breakdown of Commands & Syntax
- `chmod 777 /tmp/<work_dir>`: Grants write access so user `bandit24` can write the password output into the temporary directory you created.
- `chmod +x <script.sh>`: Marks your script as executable so the cron worker can run it.

### 5. Step-by-Step Application
1. Read the cron job and the script it runs:

```bash
cat /etc/cron.d/cronjob_bandit24
cat <script_path_from_cron>
```

2. Create a writable output directory under `/tmp` and create your helper script:

```bash
mkdir /tmp/b24_out && chmod 777 /tmp/b24_out
cat << 'EOF' > /tmp/b24_out/grab.sh
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/b24_out/pass.txt
EOF
chmod +x /tmp/b24_out/grab.sh
```

3. Copy the script into the monitored spool directory, wait ~60 seconds for cron to execute it, then read the output and clean up:

```bash
cp /tmp/b24_out/grab.sh <spool_directory_path>/
sleep 65
cat /tmp/b24_out/pass.txt
rm -rf /tmp/b24_out
```

---

## Level 24 → Level 25

### 1. Core Idea of the Level
Logged in as `bandit24`, a daemon listens on `localhost` port **`30002`** and returns the `bandit25` password if supplied with the `bandit24` password followed by a secret **4-digit numeric PIN** (`0000` to `9999`). Because the keyspace is only 10,000 combinations and the daemon accepts multiple attempts over a single TCP stream, scripting all combinations automates the check in seconds.

### 2. Objective
- Generate all 10,000 `<bandit24_password> <4-digit-PIN>` lines (`0000`–`9999`) and stream them to `localhost:30002` to obtain the `bandit25` password.

### 3. Useful Commands
- `awk` (or `seq` / `printf`)
- `nc localhost 30002`
- `grep -v` (optional, to filter out repeated failure messages)

### 4. Detailed Breakdown of Commands & Syntax
- `awk -v p="<password>"`: Passes the current password into an `awk` variable (`p`) and loops from `0` to `9999`, using `printf "%s %04d\n", p, i` so numbers are zero-padded to 4 digits (`0000`, `0001`, ..., `9999`).
- `nc localhost 30002`: Streams all generated lines over one TCP connection to the daemon.
- `grep -v "Wrong"`: Filters out failure lines so the successful response stands out immediately.

### 5. Step-by-Step Application
1. Generate all 10,000 password+PIN pairs, pipe them to port `30002`, and filter out failure responses:

```bash
awk -v p="<bandit24_password>" 'BEGIN { for (i=0; i<=9999; i++) printf "%s %04d\n", p, i }' \
  | nc localhost 30002 \
  | grep -v "Wrong"
```

---

## Level 25 → Level 26

### 1. Core Idea of the Level
Logged in as `bandit25`, the home directory contains an SSH key (`bandit26.sshkey`) for `bandit26`, but `bandit26`'s login shell in `/etc/passwd` is set to a custom script (`/usr/bin/showtext`) rather than `/bin/bash`. Because `showtext` displays ASCII art using the `more` pager and then exits immediately, shrinking your terminal window height forces `more` to pause—allowing you to invoke `vim` (`v`) and either read the password directly or escape into an interactive shell.

### 2. Objective
- Connect to `bandit26@localhost` using `bandit26.sshkey` with a shortened terminal window so `more` pauses instead of exiting.
- Escape from `more` into `vim` and spawn `/bin/bash` (or read `/etc/bandit_pass/bandit26` directly).

### 3. Useful Commands
- `cat /etc/passwd | grep bandit26` (to inspect the login shell)
- `ssh -i bandit26.sshkey bandit26@localhost -p 2220`
- Interactive `more` / `vim` commands (`v`, `:e`, `:set shell=/bin/bash`, `:shell`)

### 4. Detailed Breakdown of Commands & Syntax
- Terminal height reduction: Forces `more` to paginate output when the text exceeds the visible rows, preventing immediate exit.
- `v` (inside `more`): Opens the currently displayed file in `vim`.
- `:set shell=/bin/bash` followed by `:shell` (inside `vim`): Overrides the restricted shell variable and launches an interactive Bash session as `bandit26`.

### 5. Step-by-Step Application
1. Inspect `bandit26`'s login shell and confirm the SSH key exists:

```bash
ls -la
grep bandit26 /etc/passwd
cat /usr/bin/showtext
```

2. Shrink your terminal window height to just a few lines, then connect as `bandit26`:

```bash
ssh -i bandit26.sshkey bandit26@localhost -p 2220
```

3. When `--More--` appears at the bottom, press `v` to launch `vim`, then run the following inside `vim` to spawn a shell and read the `bandit26` password:

```text
:set shell=/bin/bash
:shell
```

```bash
cat /etc/bandit_pass/bandit26
```

---

## Level 26 → Level 27

### 1. Core Idea of the Level
Once you have an interactive shell as `bandit26` (continuing directly from the shell escape in the previous level), the `bandit26` home directory contains a setuid binary (`bandit27-do`) owned by `bandit27` that executes commands with `bandit27`'s effective privileges.

### 2. Objective
- Locate `bandit27-do` in `bandit26`'s home directory and use it to read `/etc/bandit_pass/bandit27`.

### 3. Useful Commands
- `ls -la`
- `./bandit27-do <command>`

### 4. Detailed Breakdown of Commands & Syntax
- `ls -la`: Confirms the presence and SUID bit (`-rwsr-x---`) on `bandit27-do`.
- `./bandit27-do cat /etc/bandit_pass/bandit27`: Executes `cat` with `bandit27`'s effective UID to read the restricted password file.

### 5. Step-by-Step Application
1. List files in `bandit26`'s home directory:

```bash
ls -la
```

2. Run `bandit27-do` to retrieve the `bandit27` password:

```bash
./bandit27-do cat /etc/bandit_pass/bandit27
```

---

## Level 27 → Level 28

### 1. Core Idea of the Level
Logged in as `bandit27`, the password for `bandit28` is stored inside a local **Git repository** accessible over SSH (`ssh://bandit27-git@localhost:2220/home/bandit27-git/repo`). Cloning repositories into a temporary directory under `/tmp` is the starting point for inspecting source code and version-control metadata safely.

### 2. Objective
- Clone the `bandit27-git` repository into a temporary directory under `/tmp` and read its `README` file to retrieve the `bandit28` password.

### 3. Useful Commands
- `mktemp -d` and `cd`
- `git clone`
- `ls -la` and `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo`: Clones the Git repository over SSH on port `2220` using the current level's password (`bandit27`).
- `cat README`: Displays the contents of the cloned repository's documentation file.

### 5. Step-by-Step Application
1. Create a temporary directory under `/tmp` and clone the repository:

```bash
cd "$(mktemp -d)"
git clone ssh://bandit27-git@localhost:2220/home/bandit27-git/repo
cd repo
```

2. Inspect the files and read `README`:

```bash
ls -la
cat README
```

3. Clean up the temporary directory when done:

```bash
cd ~ && rm -rf /tmp/<your_temp_dir>
```

---

## Level 28 → Level 29

### 1. Core Idea of the Level
Logged in as `bandit28`, the `bandit28-git` repository contains a `README.md` file whose password has been redacted in the latest commit. In DevSecOps and secret scanning, removing a secret in a newer commit **does not erase it** from Git history—previous commits still retain the original value.

### 2. Objective
- Clone the `bandit28-git` repository into `/tmp` and inspect its commit history to recover the `bandit29` password from an earlier commit.

### 3. Useful Commands
- `git clone`
- `git log -p` (or `git log --oneline` and `git show <commit_hash>`)

### 4. Detailed Breakdown of Commands & Syntax
- `git log -p`: Lists all commits along with the full line-by-line patch (`-p`) showing added (`+`) and removed (`-`) lines in each commit.
- `git show <commit_hash>`: Inspects the metadata and exact diff of a single commit.

### 5. Step-by-Step Application
1. Clone the repository into a temporary directory under `/tmp`:

```bash
cd "$(mktemp -d)"
git clone ssh://bandit28-git@localhost:2220/home/bandit28-git/repo
cd repo
```

2. Inspect the commit history and diffs to locate the redacted password:

```bash
git log -p
```

3. Clean up the temporary directory when done:

```bash
cd ~ && rm -rf /tmp/<your_temp_dir>
```

---

## Level 29 → Level 30

### 1. Core Idea of the Level
Logged in as `bandit29`, the default branch of `bandit29-git` states that no passwords exist in production—yet secrets are often accidentally committed on **non-default branches** (such as `dev`). Auditing all local and remote branches ensures nothing is overlooked outside `HEAD`.

### 2. Objective
- Clone the `bandit29-git` repository into `/tmp`, enumerate all branches, switch to the non-default branch, and inspect its files and history to retrieve the `bandit30` password.

### 3. Useful Commands
- `git clone`
- `git branch -a`
- `git checkout <branch_name>` (or `git switch <branch_name>`)
- `git log -p`

### 4. Detailed Breakdown of Commands & Syntax
- `git branch -a`: Lists both local and remote-tracking branches (`-a` = all).
- `git checkout <branch_name>`: Checks out the target branch so its files and commit history can be inspected.

### 5. Step-by-Step Application
1. Clone the repository into a temporary directory under `/tmp`:

```bash
cd "$(mktemp -d)"
git clone ssh://bandit29-git@localhost:2220/home/bandit29-git/repo
cd repo
```

2. List all branches, switch to the development branch, and inspect its contents and history:

```bash
git branch -a
git checkout dev
cat README.md
git log -p
```

3. Clean up the temporary directory when done:

```bash
cd ~ && rm -rf /tmp/<your_temp_dir>
```

---

## Level 30 → Level 31

### 1. Core Idea of the Level
Logged in as `bandit30`, the working tree, commit history, and branches of `bandit30-git` appear empty of secrets—because the `bandit31` password is stored inside a **Git tag** object. Release tags and unreferenced objects are easy to miss unless checked explicitly during repository audits.

### 2. Objective
- Clone the `bandit30-git` repository into `/tmp`, list its Git tags, and inspect the tagged object to obtain the `bandit31` password.

### 3. Useful Commands
- `git clone`
- `git tag`
- `git show <tag_name>`

### 4. Detailed Breakdown of Commands & Syntax
- `git tag`: Displays all tags defined in the repository.
- `git show <tag_name>`: Prints the content or commit referenced by the specified tag.

### 5. Step-by-Step Application
1. Clone the repository into a temporary directory under `/tmp`:

```bash
cd "$(mktemp -d)"
git clone ssh://bandit30-git@localhost:2220/home/bandit30-git/repo
cd repo
```

2. List all tags and display the target tag's contents:

```bash
git tag
git show <tag_name>
```

3. Clean up the temporary directory when done:

```bash
cd ~ && rm -rf /tmp/<your_temp_dir>
```

---

## Level 31 → Level 32

### 1. Core Idea of the Level
Logged in as `bandit31`, the `bandit31-git` repository instructs you (via `README.md`) to create a specific file (`key.txt`) containing a required phrase and **push** it to the remote repository. A `.gitignore` rule ignores `*.txt` files by default, so you must force-add the file before committing and pushing to trigger the remote server hook that prints the `bandit32` password.

### 2. Objective
- Clone `bandit31-git` into `/tmp`, read `README.md`, create the required file, bypass `.gitignore` with `git add -f`, commit, and push to trigger the server response.

### 3. Useful Commands
- `git clone`
- `cat README.md` and `cat .gitignore`
- `git add -f`, `git commit -m`, and `git push`

### 4. Detailed Breakdown of Commands & Syntax
- `git add -f <file>`: Forces (`-f` / `--force`) Git to stage a file even if it matches a pattern inside `.gitignore`.
- `git commit -m "<message>"`: Saves the staged snapshot to local Git history.
- `git push`: Sends the commit to the remote repository, triggering server-side hooks and displaying the server's output message.

### 5. Step-by-Step Application
1. Clone the repository into `/tmp` and review both `README.md` and `.gitignore`:

```bash
cd "$(mktemp -d)"
git clone ssh://bandit31-git@localhost:2220/home/bandit31-git/repo
cd repo
cat README.md
cat .gitignore
```

2. Create the exact file requested in `README.md`, force-stage it, commit, and push:

```bash
echo "May I come in?" > key.txt
git add -f key.txt
git commit -m "Add key.txt"
git push
```

3. Clean up the temporary directory when done:

```bash
cd ~ && rm -rf /tmp/<your_temp_dir>
```

---

## Level 32 → Level 33

### 1. Core Idea of the Level
Logged in as `bandit32`, you land inside a restricted **uppercase-only shell wrapper** (`uppershell`) that converts all lowercase characters you type into uppercase before execution. Because standard Linux commands are case-sensitive (`ls`, `/bin/sh`), typing lowercase commands fails—whereas **shell special parameter `$0`** expands directly to the underlying shell path (`/bin/sh`) without requiring any lowercase letters.

### 2. Objective
- Bypass the uppercase input filter using `$0` to drop into a standard interactive shell as `bandit33`.
- Read `/etc/bandit_pass/bandit33`.

### 3. Useful Commands
- `$0`
- `cat /etc/bandit_pass/bandit33`

### 4. Detailed Breakdown of Commands & Syntax
- `$0`: A POSIX shell special parameter representing the name/path of the current shell or script (typically `/bin/sh`). Because `$` and `0` are unaffected by uppercase conversion, evaluating `$0` spawns an unrestricted shell.
- `cat /etc/bandit_pass/bandit33`: Reads the `bandit33` password file once inside the standard shell.

### 5. Step-by-Step Application
1. Inside the `uppershell` prompt as `bandit32`, execute `$0` to escape into `/bin/sh`:

```bash
$0
```

2. Confirm your effective user and read the `bandit33` password file:

```bash
whoami
cat /etc/bandit_pass/bandit33
```

---

## Level 33 → Level 34

### 1. Core Idea of the Level
Logged in as `bandit33`, the home directory contains a final `README.txt` confirming that **Level 34 does not currently exist**—marking the official completion of the OverTheWire Bandit wargame track.

### 2. Objective
- Verify the final completion notice in `bandit33`'s home directory and consolidate lessons learned into clean portfolio documentation.

### 3. Useful Commands
- `ls -la`
- `cat README.txt`

### 4. Detailed Breakdown of Commands & Syntax
- `ls -la`: Lists the files in `bandit33`'s home directory.
- `cat README.txt`: Prints the completion message confirming the end of the current Bandit levels.

### 5. Step-by-Step Application
1. List the directory contents and read `README.txt`:

```bash
ls -la
cat README.txt
```

---

## Key Takeaways & Wrap-Up

Completing the **OverTheWire Bandit** wargame builds practical muscle memory across core Linux and security fundamentals:

- **Command-Line & Text Processing:** Navigating directories, handling unusual filenames and permissions, searching filesystems, sorting/filtering streams, and working with encodings (`Base64`, `ROT13`, hex dumps, and multi-layer archives).
- **Networking & Encryption:** Connecting over SSH (including private-key authentication), interacting with raw TCP sockets and SSL/TLS endpoints, and scanning local port ranges.
- **Permissions, Automation & Version Control:** Understanding SUID binaries, restricted shells, scheduled tasks (`cron`), and auditing Git repositories across commit history, branches, tags, `.gitignore` rules, and hooks.

> **Security Note:** This documentation focuses strictly on methodology, commands, and concepts for educational and reference purposes—no passwords, private keys, or sensitive credentials are stored here.

This write-up is part of an ongoing hands-on learning track in **Cloud Security & Cybersecurity**—continuing with practical labs, cloud environments, and real-world security workflows.
