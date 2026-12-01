# OverTheWire Bandit — Walkthrough & Study Notes

> Security & Ethics Note: No level passwords/flags are included here. Each section documents the core idea, objective, commands, detailed command breakdown, and step-by-step application for study and reference.

## About OverTheWire Bandit & Why It Matters

### Why This Platform Is Valuable
OverTheWire Bandit is a hands-on, terminal-based wargame that teaches practical Linux command-line skills and security fundamentals through real problem-solving rather than passive reading. Each level places you on a live Linux server with a specific task or constraint that requires careful inspection and experimentation.

### What It Teaches You
- Real CLI Fluency: Navigating directories, handling unusual filenames, checking permissions, searching files, filtering text streams, and comparing outputs.
- Security Mindset & Troubleshooting: Understanding how misconfigurations, permissions, or command-line parsing behaviors affect system behavior, and diagnosing issues methodically.
- Foundation for Cloud Security Engineering: Cloud servers, containers, and automation pipelines rely heavily on Linux CLI fluency and script/log inspection before advancing to cloud security labs.

### How to Get Maximum Value From It
- Type and Test: Run commands yourself, observe errors, and check help/manual documentation.
- Document the "Why": Record why a command works or fails, not just the command itself.
- Build Interview & Lab Readiness: Explaining your thought process clearly turns each solved challenge into practical experience you can articulate in interviews and labs.
## Level 0

### 1. Core Idea of the Level
This is the starting point of Bandit (bandit0). After connecting to the remote server over SSH, you land in the user's home directory and need to locate the introductory file (readme) that explains the environment and holds the initial password for the next level.

### 2. Objective
- Connect to the bandit0 environment via SSH.
- List the files in the current directory, find the readme file, and read its contents cleanly.

### 3. Useful Commands
- ls (or ls -la)
- cat

### 4. Detailed Breakdown of Commands & Syntax
- ls (list): Lists files and directories in a target path (the current directory by default). Flags like -la display all entries (-a, including hidden dot-files) in a long detailed format (-l, showing permissions, owner, group, size, and timestamp).
- cat (concatenate): Reads one or more files sequentially and prints their contents to standard output (stdout). Passing a filename (such as cat readme) opens that file and displays its text on the terminal.

### 5. Step-by-Step Application
1. List the directory contents to confirm the readme file is there:
   ls -la
2. Read the contents of readme:
   cat readme

## Level 0 → Level 1

### 1. Core Idea of the Level
In Level 0, the target file had a standard name (readme). In this level, the target file inside the bandit1 home directory is named with a single dash (-). In Linux CLI tools, a standalone dash often carries special meaning—commonly representing standard input (stdin) or standard output (stdout), or getting treated as a command flag/option.

### 2. Objective
- Read a file literally named - safely without waiting on keyboard input or confusing option parsing.
- Pass - as an explicit file path rather than stdin or a flag.

### 3. Useful Commands
- cat (with relative path ./- or input redirection <)

### 4. Detailed Breakdown of Commands & Syntax
- cat (concatenate): Reads file contents and writes them to standard output (stdout). Running bare cat - tells cat to read from standard input (stdin), causing it to wait for terminal input rather than reading a file named -.
- Relative path ./ (dot-slash):
  - . refers to the current working directory.
  - / is the path separator in Linux.
  - Writing ./- gives an explicit relative path to the file - inside the current directory so it is treated as a file path.
- Input redirection <:
  - Feeds the contents of the file on the right into the standard input (stdin) of the command on the left. With cat < -, the shell opens the file - and passes its data to cat via stdin.

### 5. Step-by-Step Application
1. Check the directory contents to confirm the - file exists:
   ls -la
2. Read the file using its relative path:
   cat ./-
3. (Optional comparison) Read it using input redirection:
   cat < -
   (If you run cat - alone and it waits for input, press Ctrl + C to interrupt and return to the prompt.)

## Level 1 → Level 2

### 1. Core Idea of the Level
In the previous level, the filename was a single dash (-). Here, the file containing the password is inside the bandit2 home directory, but its filename contains spaces (for example, a name like "spaces in this filename"). In the Linux shell, spaces are normally treated as argument/word separators, so typing the filename without quotes or escaping splits it into separate words and causes the command to look for non-existent files.

### 2. Objective
- Read a file whose name contains spaces safely without the shell breaking the name into multiple arguments.
- Learn how quoting and backslash escaping tell the shell to treat spaces as part of a single filename.

### 3. Useful Commands
- ls (or ls -la)
- cat (with quotes or backslash escaping)

### 4. Detailed Breakdown of Commands & Syntax
- cat (concatenate): Reads the contents of a target file and prints them to standard output (stdout). It expects a single valid file path argument per file to read.
- Double quotes ("..."): Tells the shell to group everything inside the quotes as a single argument, preserving spaces inside filenames while still allowing variable expansion if needed.
- Single quotes ('...'): Tells the shell to treat every character inside literally as plain text without expanding variables or special characters—very safe for filenames with spaces or special symbols.
- Backslash escaping (\ ): Putting a backslash directly before a space (like \ ) escapes that single space so the shell treats it as part of the filename instead of a word separator.

### 5. Step-by-Step Application
1. List the files in the current directory to see the exact filename with spaces:
   ls -la
2. Read the file using double quotes around the filename:
   cat "spaces in this filename"
3. (Alternative practice) Read the file using single quotes or backslash escaping:
   cat 'spaces in this filename'
   cat spaces\ in\ this\ filename
   ## Level 2 → Level 3

### 1. Core Idea of the Level
In the previous level, the filename contained spaces. Here, the password is stored inside a file located inside a subdirectory of the bandit3 home directory, and that subdirectory name contains spaces (for example, a folder name like "in here"). Because spaces separate arguments in the shell, navigating into or referencing a path inside a folder with spaces requires proper quoting or escaping.

### 2. Objective
- Access a file inside a subdirectory whose name contains spaces without the shell splitting the directory name into separate words.
- Practice handling spaces safely across directory paths and file paths.

### 3. Useful Commands
- ls (or ls -la)
- cd (optional, when changing into the directory)
- cat (with quotes or backslash escaping)

### 4. Detailed Breakdown of Commands & Syntax
- ls (list): Lists files and directories in the current or specified path. Adding -la shows hidden files and detailed metadata, which helps spot hidden files inside subdirectories as well.
- cd (change directory): Changes the current working directory of the shell to the target folder path. If the folder path has spaces, quoting or escaping is required so cd receives one complete path argument.
- cat (concatenate): Reads the target file and prints its contents to standard output (stdout). You can either cd into the folder first and run cat on the filename, or pass the full relative path directly to cat.
- Double quotes ("..."): Groups the entire path string into a single argument while keeping spaces intact.
- Single quotes ('...'): Treats all characters literally without shell variable expansion or special character interpretation.
- Backslash escaping (\ ): Escapes individual spaces in the path (such as "in\ here/filename") so the shell reads the space as part of the name.

### 5. Step-by-Step Application
1. List the current directory to see the exact subdirectory name with spaces:
   ls -la
2. Read the target file directly using quotes around the path:
   cat "in here/..."
3. (Alternative workflow) Move into the directory first, check its contents, and read the file:
   cd "in here"
   ls -la
   cat ...
## Level 3 → Level 4

### 1. Core Idea of the Level
In the previous level, the password was inside a subdirectory with spaces in its name. Here, the password is stored inside a hidden file inside a directory called `inhere` inside the bandit4 home directory. In Linux, filenames starting with a dot (`.`) are hidden by default when you run a basic directory listing, so you need the right options to reveal hidden entries and inspect them safely.

### 2. Objective
- Reveal hidden files inside the `inhere` directory and read the password stored in the hidden file.
- Practice using `ls -la` (and `cd`) to inspect hidden dot-files without guessing filenames.

### 3. Useful Commands
- `cd`
- `ls -la` (or `ls -a`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `cd` (change directory): Changes the current working directory of the shell to the target folder (such as `cd inhere`). Without arguments, `cd` returns you to your home directory.
- `ls` (list): Lists files and directories in a path.
  - `-a` (`--all`): Includes entries starting with a dot (`.`), such as hidden files (`.hidden`), `.` (current directory), and `..` (parent directory).
  - `-l`: Uses the long listing format showing permissions, link count, owner, group, file size, modification time, and name. Combining them as `ls -la` gives the clearest picture of hidden files and their sizes/permissions.
- `cat` (concatenate): Reads the target hidden file (for example, `cat .hidden`) and prints its contents to standard output (`stdout`). Remember to include the leading dot in the filename.

### 5. Step-by-Step Application
1. Move into the `inhere` directory and list all files including hidden ones:
   cd inhere
   ls -la
2. Read the hidden file containing the password (replace `.filename` with the exact hidden filename shown):
   cat .filename
## Level 4 → Level 5

### 1. Core Idea of the Level
In the previous level, there was one hidden file inside `inhere`. Here, the `inhere` directory inside the `bandit5` home directory contains multiple files (such as `-file00` through `-file09`), and only one of them contains human-readable text suitable as a password—the others are binary, random, or non-printable data. Opening every file blindly with `cat` can print garbage/binary characters to the terminal and waste time.

### 2. Objective
- Inspect the files inside `inhere` efficiently to identify which file contains human-readable text.
- Read the human-readable file cleanly without flooding the terminal with binary output.

### 3. Useful Commands
- `cd`
- `file` (especially with wildcard globbing like `./*`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `cd` (change directory): Moves into the target directory (`cd inhere`) so relative paths refer cleanly to the files inside it.
- `file`: Determines a file's type by inspecting its contents and headers rather than trusting its filename or extension. For example, it distinguishes plain ASCII/UTF-8 text from binary data, executables, or compressed archives.
- Wildcard `*` (glob): Matches zero or more characters in filenames within the shell. Running `file ./*` asks `file` to inspect every entry in the current directory in a single command (using `./*` is safer than `*` alone in case a filename starts with `-`).
- `cat` (concatenate): Reads the chosen human-readable text file and prints its contents to standard output (`stdout`).

### 5. Step-by-Step Application
1. Move into `inhere` and check the type of every file inside it:
   cd inhere
   file ./*
2. Spot the entry reported as human-readable text (for example, `ASCII text` or `UTF-8 text`), then read it with `cat`:
   cat ./-file07
## Level 5 → Level 6

### 1. Core Idea of the Level
In the previous level, all candidate files were inside a single subdirectory (`inhere`), so checking file types with `file ./*` was enough. Here, the password is hidden somewhere inside a directory tree (such as `inhere` or its nested subdirectories) belonging to `bandit6`, and it matches very specific attributes: human-readable text, a specific file size (for example, `1033` bytes), and not executable. Manually checking every folder and file by hand would be slow and error-prone, so searching by criteria using `find` is the clean approach.

### 2. Objective
- Locate a file matching specific size, readability, and non-executable properties across a directory hierarchy.
- Practice combining search predicates in `find` and suppressing permission errors cleanly.

### 3. Useful Commands
- `find` (with `-type f`, `-size`, `! -executable`, `-readable`, and `2>/dev/null`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `find`: Searches for files and directories starting from a given path (such as `.` or `inhere`) based on expressions/filters.
  - `-type f`: Matches regular files only (excluding directories, symlinks, sockets, etc.).
  - `-size 1033c`: Matches files whose exact size is `1033` bytes (`c` stands for bytes in GNU `find`; other units include `k` for kilobytes and `M` for megabytes).
  - `! -executable`: Negates (`!`) the `-executable` test so only non-executable files are matched.
  - `-readable`: Matches files readable by the current user.
- `2>/dev/null`: Redirects file descriptor `2` (standard error, `stderr`) to `/dev/null` (the null device that discards unwanted output), keeping error messages like "Permission denied" out of your results.
- `cat`: Reads the matching file path and prints its contents to standard output (`stdout`).

### 5. Step-by-Step Application
1. Run `find` from the current directory (or `inhere`) filtering by regular file type, exact byte size, readability, and non-executability while hiding errors:
   find . -type f -size 1033c -readable ! -executable 2>/dev/null
2. Inspect the resulting file path and read its contents with `cat`:
   cat <path_found>
## Level 6 → Level 7

### 1. Core Idea of the Level
In the previous level, the target file lived inside the local directory hierarchy. Here, the password is stored somewhere on the entire server filesystem (not just inside the `bandit7` home directory), and it matches a very specific ownership and size profile: owned by user `bandit7`, owned by group `bandit6`, and a specific file size (for example, `33` bytes). Searching the whole filesystem without filtering errors or restricting ownership/size would produce overwhelming noise and permission errors.

### 2. Objective
- Locate a file anywhere on the filesystem matching a specific user owner, group owner, and byte size.
- Suppress `Permission denied` error messages cleanly so only relevant matches appear.

### 3. Useful Commands
- `find` (with `/`, `-user`, `-group`, `-size`, `-type f`, and `2>/dev/null`)
- `cat`

### 4. Detailed Breakdown of Commands & Syntax
- `find`: Recursively searches directory trees starting from a given root path.
  - `/`: Starts the search from the root directory of the entire filesystem.
  - `-user bandit7`: Matches files owned by the user `bandit7`.
  - `-group bandit6`: Matches files belonging to the group `bandit6`.
  - `-size 33c`: Matches files whose exact size is `33` bytes (`c` = bytes).
  - `-type f`: Restricts results to regular files.
- `2>/dev/null`: Redirects standard error (`stderr`, file descriptor `2`) to `/dev/null` so unreadable system directories (`Permission denied`) don't clutter the terminal.
- `cat`: Reads the matching file path and prints its contents to standard output (`stdout`).

### 5. Step-by-Step Application
1. Search the filesystem for a regular file owned by `bandit7`, grouped under `bandit6`, with exact size `33` bytes while hiding permission errors:
   find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
2. Read the file returned by `find`:
   cat <path_found>
## Level 7 → Level 8

### 1. Core Idea of the Level
In the previous level, you searched the filesystem by ownership and size to find the target file. Here, the password for `bandit8` is stored inside a text file (such as `data.txt` in the home directory) right next to a specific keyword (such as `millionth`). Because the file can contain many lines, reading it line by line with the naked eye would be slow and easy to miss, so filtering lines that match the keyword is the direct way to locate the secret.

### 2. Objective
- Search a text file for lines containing a specific keyword to extract the password cleanly.
- Practice using `grep` for fast, targeted text filtering on the command line.

### 3. Useful Commands
- `ls` (or `ls -la`)
- `grep`

### 4. Detailed Breakdown of Commands & Syntax
- `ls -la`: Lists files in the current directory (including hidden files) with details like size and permissions so you can verify the target file name before searching.
- `grep`: Searches input lines for a pattern (or literal string) and prints matching lines to standard output (`stdout`). Running `grep "millionth" data.txt` checks every line of `data.txt` and displays only the lines containing `millionth`.

### 5. Step-by-Step Application
1. Confirm the target file exists in the current directory:
   ls -la
2. Filter the file for lines containing the target keyword:
   grep "millionth" data.txt
## Level 8 → Level 9

### 1. Core Idea of the Level
In the previous level, the password appeared next to a clear keyword on a single line. Here, the password for `bandit9` is inside a text file (such as `data.txt` in the home directory) where almost every line is repeated multiple times, and the password is the **only line that occurs once** (unique). Scanning thousands of lines manually is impractical, so sorting the lines and counting/filtering unique occurrences is the clean solution.

### 2. Objective
- Find the single non-repeated (unique) line inside a file filled with duplicate lines.
- Practice combining `sort` and `uniq` through a pipe (`|`) to filter data streams efficiently.

### 3. Useful Commands
- `sort`
- `uniq -u` (or `uniq -c`)
- Pipe `|`

### 4. Detailed Breakdown of Commands & Syntax
- `sort`: Reads lines from a file or `stdin` and sorts them alphabetically/lexicographically. Sorting is required before `uniq` because `uniq` only detects consecutive duplicate lines.
- Pipe `|`: Connects the standard output (`stdout`) of the command on the left directly to the standard input (`stdin`) of the command on the right, chaining commands without creating temporary files.
- `uniq`: Filters adjacent matching lines from sorted input.
  - `-u` (`--unique`): Prints only lines that appear **once** (no duplicates).
  - `-c` (`--count`): Prefixes each output line with the number of times it occurred, making it easy to spot a count of `1` alongside duplicate counts.

### 5. Step-by-Step Application
1. Sort the file lines and print only the line that appears once:
   sort data.txt | uniq -u
2. (Alternative view) Sort the file and show occurrence counts for each line:
   sort data.txt | uniq -c

## Level 9 → Level 10

### 1. Core Idea of the Level
In the previous level, the password was the single unique line in a text file. Here, the password for `bandit10` is inside a file (such as `data.txt` in the home directory) that contains mostly non-human-readable or binary/junk characters, with the password appearing as one of the few **human-readable strings** preceded by a clear marker/pattern (such as `=` signs). Opening the file directly with `cat` can mix readable text with unprintable characters, whereas extracting printable strings makes it easy to spot.

### 2. Objective
- Extract human-readable strings from a file containing mixed or non-printable data and locate the password cleanly.
- Practice using `strings` and filtering the resulting text with `grep`.

### 3. Useful Commands
- `strings`
- `grep`
- Pipe `|`

### 4. Detailed Breakdown of Commands & Syntax
- `strings`: Scans a file or binary/mixed data stream and prints sequences of printable characters (by default, sequences of at least 4 printable characters). This lets you pull readable text out of files that contain binary bytes or control characters.
- Pipe `|`: Connects the standard output (`stdout`) of `strings` directly to the standard input (`stdin`) of `grep` so you can filter the extracted readable strings on the fly.
- `grep`: Searches incoming lines for a matching pattern or substring (such as `=`) and outputs only the matching lines.

### 5. Step-by-Step Application
1. Extract human-readable strings from `data.txt` and filter for lines matching the expected pattern (for example, `=`):
   strings data.txt | grep "="
2. (Optional inspection) View all extracted printable strings first if you want to see the context around the match:
   strings data.txt

## Level 10 → Level 11

### 1. Core Idea of the Level
In the previous level, you extracted human-readable strings from mixed or binary-looking data. Here, the password for `bandit11` is inside a file (such as `data.txt` in the home directory) that contains human-readable text encoded in **Base64**. Base64 is a common encoding scheme (not encryption) used to represent binary or text data using a standard 64-character ASCII alphabet, often ending with `=` padding characters.

### 2. Objective
- Decode Base64-encoded text from a file to reveal the plain-text password cleanly.
- Understand the difference between encoding (like Base64) and cryptographic encryption.

### 3. Useful Commands
- `cat`
- `base64 -d` (with pipe `|` or input redirection `<`)

### 4. Detailed Breakdown of Commands & Syntax
- `cat`: Reads the contents of a file (such as `data.txt`) and writes them to standard output (`stdout`).
- Pipe `|`: Passes the output stream (`stdout`) of `cat data.txt` directly into the standard input (`stdin`) of `base64 -d`.
- `base64`: Encodes or decodes data using the Base64 format.
  - `-d` (`--decode`): Instructs `base64` to decode incoming Base64 data back into its original form rather than encoding plain text into Base64.

### 5. Step-by-Step Application
1. Read `data.txt` and pipe its contents into `base64 -d` to decode it:
   cat data.txt | base64 -d
2. (Alternative approach) Pass the file directly to `base64 -d`:
   base64 -d data.txt

## Level 11 → Level 12

### 1. Core Idea of the Level
In the previous level, the password was encoded in Base64. Here, the password for `bandit12` is inside a file (such as `data.txt` in the home directory) where all letters have been rotated by **13 positions** in the Latin alphabet (**ROT13**)—uppercase letters stay uppercase, lowercase letters stay lowercase, and non-alphabetic characters (like numbers or symbols) stay unchanged. ROT13 is a simple substitution/rotation cipher (symmetric, meaning applying ROT13 twice restores the original text).

### 2. Objective
- Decode ROT13-shifted text from a file to recover the readable password cleanly.
- Practice character-by-character translation using `tr` with character ranges.

### 3. Useful Commands
- `cat`
- `tr` (with `'A-Za-z'` and `'N-ZA-Mn-za-m'`)
- Pipe `|`

### 4. Detailed Breakdown of Commands & Syntax
- `cat`: Reads the contents of `data.txt` and sends them to standard output (`stdout`).
- Pipe `|`: Connects `cat`'s output (`stdout`) to `tr`'s input (`stdin`).
- `tr` (translate/delete characters): Reads from `stdin` and translates characters from the first set into the corresponding characters in the second set:
  - `'A-Za-z'`: Represents all uppercase letters (`A` through `Z`) followed by all lowercase letters (`a` through `z`).
  - `'N-ZA-Mn-za-m'`: Represents the 13-letter shifted alphabet (`N`–`Z` then `A`–`M` for uppercase, and `n`–`z` then `a`–`m` for lowercase), mapping each letter to its ROT13 counterpart.

### 5. Step-by-Step Application
1. Read `data.txt` and translate ROT13 characters back to normal text using `tr`:
   cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
## Level 12 → Level 13

### 1. Core Idea of the Level
In the previous level, the text was encoded with ROT13. Here, the password for `bandit13` is stored inside a file (such as `data.txt` in the home directory) that was created as a **hex dump** (`xxd` format) of a file that has been **repeatedly compressed** (for example, using `gzip`, `bzip2`, and `tar`). Because the home directory on Bandit is read-only or restricted for creating files, working inside a temporary directory under `/tmp` avoids permission errors and keeps your workspace clean.

### 2. Objective
- Convert the hex dump back into raw binary data, identify each compression format as it is unpacked, and decompress/extract layer by layer until the plain-text password file is revealed.
- Work cleanly inside a temporary directory under `/tmp` without leaving clutter on the system.

### 3. Useful Commands
- `mktemp -d` (or `mkdir` inside `/tmp`) and `cd`
- `xxd -r` (reverse hex dump)
- `file`
- `gzip -d` (or `gunzip`), `bzip2 -d` (or `bunzip2`), and `tar -xf`

### 4. Detailed Breakdown of Commands & Syntax
- `mktemp -d`: Creates a new, unique temporary directory (typically under `/tmp`) and prints its path so you can safely create/extract files without permission issues.
- `xxd`: Creates or reverses a hexadecimal dump of binary data.
  - `-r` (`-revert`): Converts a hex dump back into raw binary bytes.
- `file`: Inspects the magic bytes/header of a file to identify its real format (such as `gzip compressed data`, `bzip2 compressed data`, `POSIX tar archive`, or `ASCII text`) regardless of filename.
- `gzip -d`: Decompresses a `.gz` (gzip) file (`-d` = decompress).
- `bzip2 -d`: Decompresses a `.bz2` (bzip2) file (`-d` = decompress).
- `tar -xf`: Extracts files from a `.tar` archive (`-x` = extract, `-f` = specify archive filename).

### 5. Step-by-Step Application
1. Create a temporary directory and move into it:
   mkdir /tmp/bandit13_work && cd /tmp/bandit13_work
2. Reverse the hex dump from the original file into a working binary file:
   xxd -r ~/data.txt > stage1.bin
3. Check the file type and decompress/extract iteratively until you reach plain text:
   file stage1.bin
   # Use gzip -d, bzip2 -d, or tar -xf according to what `file` reports, checking `file` again after each step
   cat <final_extracted_file>
4. Clean up your temporary directory when done:
   cd ~ && rm -rf /tmp/bandit13_work
## Level 13 → Level 14

### 1. Core Idea of the Level
In previous levels, you logged in to each new Bandit user using a password discovered along the way. Here, instead of a password inside a file, you are given an **SSH private key** file (for example, `sshkey.private` in the `bandit13` home directory) that can be used to authenticate directly as `bandit14`. In SSH security, private key authentication relies on cryptographic key pairs (public key on the server, private key kept secret by the client) and strict file permissions (`chmod 600`) so SSH refuses insecurely readable keys.

### 2. Objective
- Authenticate via `SSH` as `bandit14` using the provided private key file (and target port/hostname if required).
- Understand how key-based SSH authentication works and why protecting private key permissions matters.

### 3. Useful Commands
- `ls -la`
- `chmod 600` (if copying the key to a writable location like `/tmp` and adjusting permissions)
- `ssh -i <private_key_file> bandit14@localhost -p <port>`

### 4. Detailed Breakdown of Commands & Syntax
- `ssh` (Secure Shell): Connects securely to a remote or local host over an encrypted channel.
  - `-i <identity_file>`: Specifies the path to the private key file used for public-key authentication instead of typing a password.
  - `bandit14@localhost`: Targets user `bandit14` on `localhost` (the current Bandit server; or use the remote Bandit hostname if connecting from outside).
  - `-p <port>`: Specifies the SSH port number (`-p` is lowercase for `ssh`, unlike `-P` for `scp`).
- `chmod 600 <file>`: Sets file permissions so only the owner can read and write (`rw-------`), blocking group and others from accessing a private key.

### 5. Step-by-Step Application
1. Inspect the home directory to confirm the private key file is present:
   ls -la
2. Connect as `bandit14` using the private key file (replace `<key_file>` and `<port>` with the actual key name and Bandit SSH port):
   ssh -i <key_file> bandit14@localhost -p <port>
3. (If copying the key to `/tmp` first) Restrict permissions before using it with `ssh`:
   chmod 600 /tmp/<key_file>
   ssh -i /tmp/<key_file> bandit14@localhost -p <port>
## Level 14 → Level 15

### 1. Core Idea of the Level
In the previous level, you authenticated as `bandit14` using a private SSH key. Here, the password for `bandit15` can be retrieved by submitting the current level's password (`bandit14` password) to a **local network port** (`30000`) on `localhost` (`127.0.0.1`). In networking and security troubleshooting, testing how a local service responds over TCP is a foundational skill before moving on to encrypted (TLS/SSL) connections and firewall/port auditing.

### 2. Objective
- Connect to `localhost` on port `30000` over TCP, send the current password, and read the server's response containing the `bandit15` password.
- Practice interacting with network sockets from the command line using `nc` (`netcat`).

### 3. Useful Commands
- `nc` (`netcat`)

### 4. Detailed Breakdown of Commands & Syntax
- `nc` (`netcat`): A versatile networking utility for reading and writing data across TCP or UDP network connections.
  - `localhost` (or `127.0.0.1`): Refers to the local loopback interface on the current machine itself.
  - `30000`: The destination TCP port number on `localhost` where the challenge service is listening.
  - Once the connection opens, typing or pasting the input line and pressing `Enter` sends it to the service and prints any reply back to `stdout`.

### 5. Step-by-Step Application
1. Open a TCP connection to `localhost` on port `30000`:
   nc localhost 30000
2. Paste or type the current level's password when prompted (or directly into the open session) and press `Enter` to receive the next password, then close the connection (`Ctrl + C` or `Ctrl + D`).
## Level 15 → Level 16

### 1. Core Idea of the Level
In the previous level, you sent the current password over a plain-text TCP connection to port 30000 on localhost. Here, the service on port 30001 on localhost expects an SSL/TLS-encrypted connection rather than raw unencrypted text. In cloud security and network engineering, understanding how TLS wraps traffic—and how CLI tools negotiate an encrypted session—is essential when inspecting services or troubleshooting encrypted endpoints.

### 2. Objective
- Connect to localhost on port 30001 using an SSL/TLS client, submit the current level's password, and retrieve the bandit16 password.
- Practice establishing encrypted socket sessions from the command line using OpenSSL (or Ncat with SSL).

### 3. Useful Commands
- openssl s_client -connect localhost:30001 -quiet (or without -quiet to inspect handshake/certificate details)
- ncat --ssl localhost 30001 (if ncat is available)

### 4. Detailed Breakdown of Commands & Syntax
- openssl: A command-line toolkit for SSL/TLS protocols, certificates, and cryptographic operations.
  - s_client: Implements a generic SSL/TLS client that connects to a remote or local host over SSL/TLS.
  - -connect localhost:30001: Specifies the target host and TCP port (localhost on port 30001).
  - -quiet: Suppresses verbose certificate chain and handshake status messages so you focus on the interactive session and response (omitting -quiet is useful when you want to inspect certificate details or debug TLS handshakes).
- ncat --ssl: Connects to the target host and port using SSL/TLS encryption when Ncat is installed.

### 5. Step-by-Step Application
1. Start an SSL/TLS client connection to localhost on port 30001:
   openssl s_client -connect localhost:30001 -quiet
2. Once the TLS session is established, paste or type the current password and press Enter to receive the next password, then exit cleanly (Ctrl + C or Ctrl + D).
## Level 16 → Level 17

### 1. Core Idea of the Level
In the previous level, you connected over SSL/TLS to port 30001 on localhost. Here, there is a range of ports (such as ports 31000 to 32000) on localhost where only one or a few ports speak SSL/TLS—and the service on the matching SSL/TLS port returns an SSH private key for bandit17 rather than a plain-text password. In real security assessments, scanning a port range and identifying which ports actually run TLS services is a key recon step before inspecting banners or authentication keys.

### 2. Objective
- Identify which port in the specified localhost range speaks SSL/TLS and returns an SSH private key.
- Save the retrieved private key safely (such as inside a temporary directory under /tmp with restricted permissions) and authenticate via SSH as bandit17.

### 3. Useful Commands
- nmap -sV or nmap -p <start-end> localhost (if available)
- openssl s_client -connect localhost:<port> -quiet
- mktemp -d, chmod 600, and ssh -i <key_file> bandit17@localhost -p <ssh_port>

### 4. Detailed Breakdown of Commands & Syntax
- nmap: A network exploration and port-scanning utility.
  - -p <start-end>: Scans a specific port range (for example, -p 31000-32000) instead of default ports.
  - -sV: Probes open ports to determine service/version info (helping spot SSL/TLS services).
- openssl s_client -connect localhost:<port> -quiet: Connects to a candidate port using SSL/TLS so you can send the current password and see if it responds with a private key block (such as -----BEGIN OPENSSH PRIVATE KEY----- or -----BEGIN RSA PRIVATE KEY-----).
- chmod 600 <key_file>: Sets read/write permissions exclusively for the file owner (rw-------), which SSH requires for private keys.
- ssh -i <key_file> bandit17@localhost -p <ssh_port>: Connects as bandit17 using the saved private key file and specified SSH port.

### 5. Step-by-Step Application
1. Scan the target port range on localhost to find open ports and see which one runs SSL/TLS:
   nmap -p 31000-32000 -sV localhost
2. Connect via SSL/TLS to the matching port, enter the current password, and check the response for an SSH private key:
   openssl s_client -connect localhost:<port> -quiet
3. Create a temporary folder under /tmp, save the private key cleanly, set permissions to 600, and log in as bandit17:
   mkdir /tmp/bandit17_key && cd /tmp/bandit17_key
   # Save the private key into a file (e.g., id_bandit17)
   chmod 600 id_bandit17
   ssh -i id_bandit17 bandit17@localhost -p <ssh_port>
## Level 17 → Level 18

### 1. Core Idea of the Level
In the previous level, you retrieved an SSH private key over SSL/TLS to log in as bandit17. Here, inside the bandit17 home directory, there are two files (such as passwords.old and passwords.new) that look almost identical, and the password for bandit18 is the line that changed between them. In system administration and security auditing, comparing configuration files, logs, or snapshots line by line is essential for spotting subtle changes or drift.

### 2. Objective
- Compare the two files in the home directory to pinpoint the exact line added or modified that contains the bandit18 password.
- Practice line-by-line file comparison using diff.

### 3. Useful Commands
- ls -la
- diff <file1> <file2>

### 4. Detailed Breakdown of Commands & Syntax
- ls -la: Lists all files in the current directory (including hidden ones) with details so you can verify the exact filenames to compare.
- diff <file1> <file2>: Compares two text files line by line and prints the minimal set of differences needed to turn <file1> into <file2>.
  - Lines prefixed with < (or -) indicate lines present in the first file (<file1>).
  - Lines prefixed with > (or +) indicate lines present in the second file (<file2>).

### 5. Step-by-Step Application
1. List the files in the home directory to see the two files to compare:
   ls -la
2. Run diff between the two files to highlight the changed/new line:
   diff passwords.old passwords.new
## Level 18 → Level 19

### 1. Core Idea of the Level
In the previous level, you compared two files to find the changed line containing the password. Here, logging in via SSH as bandit18 normally runs a login shell or profile configuration that immediately disconnects/exits your interactive session—yet you can still execute a command directly on the remote server during the SSH connection before any interactive shell exit logic runs, and read the password file (such as readme) in bandit18's home directory. In security and cloud operations, understanding how SSH command execution differs from an interactive login shell is a practical technique for automation, debugging, and restricted accounts.

### 2. Objective
- Retrieve the contents of the password file inside bandit18's home directory despite an immediate logout/exit during standard interactive login.
- Practice passing a remote command directly to ssh instead of dropping into an interactive shell that closes immediately.

### 3. Useful Commands
- ssh <user>@<host> -p <port> <command> (for example, cat readme)

### 4. Detailed Breakdown of Commands & Syntax
- ssh: Connects to a remote host over SSH.
  - bandit18@<host>: Specifies the target username (bandit18) and hostname/address.
  - -p <port>: Specifies the SSH port number.
  - <command> (such as cat readme): When appended at the end of an ssh command, SSH executes that specific command on the remote server in bandit18's context, prints its output to your local terminal, and exits cleanly without relying on an interactive login shell session.

### 5. Step-by-Step Application
1. Run ssh with the remote command to read the password file directly (replace <host>, <port>, and <file> with the actual target details):
   ssh bandit18@<host> -p <port> cat readme
## Level 19 → Level 20

### 1. Core Idea of the Level
In the previous level, you executed a remote command directly over SSH to bypass an immediate shell logout. Here, inside the bandit19 home directory, there is a setuid binary (a program with the SUID permission bit set, such as bandit20-do) that executes commands with the privileges of its owner (bandit20). In Linux security and privilege escalation studies, SUID binaries are classic examples of how programs run under a different effective user ID (EUID)—meaning if a binary runs another command or script safely/unsafely, it acts with the target user's permissions rather than yours.

### 2. Objective
- Inspect the binary in the home directory, understand how it behaves when executed, and use it to read the password file for bandit20 (typically stored under /etc/bandit_pass/bandit20).
- Practice identifying SUID permissions and running privileged helper binaries safely.

### 3. Useful Commands
- ls -la
- ./<binary_name> (for example, ./bandit20-do <command>)

### 4. Detailed Breakdown of Commands & Syntax
- ls -la: Lists files with detailed permissions. Look for an "s" in the owner execute position (such as -rwsr-x---), which indicates the SUID (Set User ID) bit is active.
- ./<binary_name>: Runs the executable located in the current working directory. When a SUID binary runs, its effective user ID (EUID) becomes the file owner's user ID (bandit20), allowing it to access resources owned by bandit20 that bandit19 cannot read directly.

### 5. Step-by-Step Application
1. List the files in the home directory and check their permissions:
   ls -la
2. Run the SUID binary with no arguments first (or check its usage message) to see how it expects arguments:
   ./bandit20-do
3. Pass the command to read the target password file using the SUID binary's privileges:
   ./bandit20-do cat /etc/bandit_pass/bandit20
## Level 20 → Level 21

### 1. Core Idea of the Level
In the previous level, you used a setuid binary to run a command as bandit20. Here, there is a setuid binary in the home directory (such as suconnect) that connects to a TCP port on localhost (for example, port 4444 or a port you specify), reads a line from that connection, compares it to the current level's password, and if they match, sends back the password for bandit21. Because the binary runs with bandit20 privileges, you need a local listener running in the background on that port to send the current password when suconnect connects to it.

### 2. Objective
- Start a local TCP listener on a chosen port that sends the current password when a client connects, then run the setuid binary pointing to that port to receive the bandit21 password.
- Practice running background network listeners and managing background jobs in the shell.

### 3. Useful Commands
- nc -l -p <port> (or nc -l <port>, depending on the netcat version installed)
- Background operator & and jobs / fg
- ./suconnect <port>

### 4. Detailed Breakdown of Commands & Syntax
- nc -l -p <port> (or nc -l <port>): Puts netcat into listen mode (-l) on a specified local TCP port (-p <port> or <port>) so it waits for an incoming connection instead of initiating one.
- & (background operator): Appending & to a command runs it in the background so your shell prompt returns immediately and you can run the next command (such as ./suconnect <port>) in the same session.
- ./suconnect <port>: Executes the setuid helper binary in the current directory, instructing it to connect to localhost on <port>, authenticate using the current password, and output the next password on success.
- jobs / fg: Lists background jobs started in the current shell (jobs) or brings a background job back to the foreground (fg) when you want to inspect or terminate it cleanly.

### 5. Step-by-Step Application
1. Start a netcat listener in the background on a free port (e.g., 4444) that sends the current password upon connection:
   (echo "<current_password>") | nc -l -p 4444 &
2. Run the setuid binary pointing to that same port:
   ./suconnect 4444
3. Check active background jobs and clean up if the listener stays open:
   jobs
   fg
   # Press Ctrl + C if needed to stop a hanging listener
## Level 21 → Level 22

### 1. Core Idea of the Level
In the previous level, you interacted with a setuid binary over a local TCP port. Here, a scheduled job (cron job) runs periodically on the system to execute a script or command that prepares or copies the password for bandit22 into a readable location. In Linux operations and security auditing, scheduled tasks (cron) are common automation mechanisms—and reviewing cron configurations and the scripts they invoke helps you trace how files and permissions are managed automatically.

### 2. Objective
- Locate and read the cron job configuration or script related to bandit22 to see where the password is placed or how it is generated.
- Practice inspecting scheduled task definitions and reading target output files cleanly.

### 3. Useful Commands
- ls -la
- cat (to inspect cron entries, referenced scripts, and target files)

### 4. Detailed Breakdown of Commands & Syntax
- ls -la: Lists files and hidden entries in the current directory or inspected path, including timestamps and permissions.
- cat <path>: Displays the contents of a cron definition, shell script, or target file directly to standard output (stdout) so you can trace what path or command is used.

### 5. Step-by-Step Application
1. Check the current directory and locate the relevant cron configuration or script referenced for bandit22:
   ls -la
2. Read the cron entry and any script it calls to identify the destination file path:
   cat <cron_or_script_path>
3. Read the target file containing the bandit22 password:
   cat <target_file_path>
## Level 22 → Level 23

### 1. Core Idea of the Level
In the previous level, you traced a scheduled task (cron job) and script to find where the password file was written. Here, another scheduled task runs a script for bandit23 that derives the output filename dynamically—typically using a hashing function (such as MD5) applied to a string or username expression (like "I am user bandit23" or similar logic inside the script). Reading the script carefully lets you see the exact input string and hashing command used to name the target file instead of guessing.

### 2. Objective
- Inspect the cron job and associated script for bandit23 to understand how the target filename is computed.
- Compute the expected filename cleanly and read the resulting file to obtain the bandit23 password.

### 3. Useful Commands
- cat (to read the cron configuration and script)
- echo and md5sum (or sha256sum depending on the script logic) with pipe | and awk / cut

### 4. Detailed Breakdown of Commands & Syntax
- cat <path>: Reads the cron definition or script file so you can see the exact naming rule and file path.
- echo "<string>": Outputs a literal string to standard output (stdout) without a trailing newline if -n is used (check the script to see whether a newline is included).
- md5sum: Computes a 128-bit MD5 message digest of its input and prints the hex hash followed by the filename/indicator (- for stdin).
- Pipe |: Connects the output of one command to the input of the next command.
- awk '{print $1}': Extracts the first whitespace-separated field (the hex hash itself) from md5sum's output so you can cleanly build the target path.

### 5. Step-by-Step Application
1. Read the cron entry and the script it executes for bandit23:
   cat <cron_or_script_path>
2. Reproduce the exact input string/logic shown in the script and generate the hash:
   echo "<exact_script_string>" | md5sum | awk '{print $1}'
3. Use the resulting hash in the target path reported by the script and read the password file:
   cat <directory>/<hash_output>
## Level 23 → Level 24

### 1. Core Idea of the Level
In the previous level, a script computed a dynamic filename using a hash to store the next password. Here, a scheduled script runs periodically and checks a specific directory (such as a spool or drop directory) for newly created files, executes or processes them as user bandit24, and removes/moves them afterward. In real-world automation and security, privileged workers watching drop directories or executing user-supplied files can become a security risk if file permissions, symlinks, or cleanup logic aren't handled carefully.

### 2. Objective
- Inspect the cron job and script to see which directory is monitored and how files inside it are handled.
- Place a clean command/script inside the monitored directory (such as reading the password file under /etc/bandit_pass/bandit24 and writing it to a readable location in /tmp) so it runs with bandit24's privileges.

### 3. Useful Commands
- cat (to inspect the cron entry and script)
- mktemp -d or mkdir inside /tmp (for a writable output destination)
- cp or mv or a short shell command inside the spool directory

### 4. Detailed Breakdown of Commands & Syntax
- cat <path>: Displays the contents of the cron configuration and script so you can see the watched directory path and execution behavior.
- /tmp: A world-writable temporary directory on Linux where you can create a subdirectory or output file owned by your user to collect output safely.
- chmod: Adjusts file or directory permissions so files written or read across users remain accessible as intended.

### 5. Step-by-Step Application
1. Read the cron entry and referenced script to locate the watched directory:
   cat <cron_or_script_path>
2. Create a writable directory or output file under /tmp:
   mkdir /tmp/bandit24_out && chmod 777 /tmp/bandit24_out
3. Place the command/script in the monitored directory so it runs as bandit24 and writes the password to your output file under /tmp, then read the output file once processed:
   cat /tmp/bandit24_out/<output_file>
## Level 24 → Level 25

### 1. Core Idea of the Level
In the previous level, a scheduled job executed commands/scripts placed in a monitored directory. Here, a daemon/service listens on a local TCP port (such as port 30002 on localhost) and asks for the current level's password followed by a **4-digit numeric PIN** (from `0000` to `9999`). Because there are only 10,000 possible 4-digit PINs, testing them by hand one by one would take forever, whereas generating all combinations (`0000`–`9999`) paired with the current password and sending them over a single connection automates the check cleanly.

### 2. Objective
- Generate all 4-digit numeric PINs (`0000` through `9999`) paired with the current password and send them to the local service on port 30002 to receive the bandit25 password.
- Practice generating numeric sequences and sending structured input over a TCP socket from the command line.

### 3. Useful Commands
- awk (or seq / printf) to generate `<current_password> <4-digit-pin>` lines from `0000` to `9999`
- nc localhost 30002 (or /dev/tcp/<host>/<port> in bash)

### 4. Detailed Breakdown of Commands & Syntax
- awk: A text-processing language and CLI tool capable of loops, arithmetic, and formatted output (`printf "%s %04d\n", pass, i`), where `%04d` pads numbers with leading zeros so `0` becomes `0000` and `42` becomes `0042`.
- nc localhost 30002: Opens a TCP connection to `localhost` on port `30002`, streams generated lines from `stdin` to the service, and prints any server response back to `stdout`.

### 5. Step-by-Step Application
1. Generate `<current_password> <4-digit-pin>` pairs for `0000`–`9999` and pipe them into the local TCP service on port `30002` (filter out repeated prompt noise if needed):
   awk -v p="<current_password>" 'BEGIN { for (i=0; i<=9999; i++) printf "%s %04d\n", p, i }' | nc localhost 30002
## Level 25 → Level 26

### 1. Core Idea of the Level
In the previous level, you sent automated combinations over a TCP socket to a local service. Here, logging in via SSH as `bandit26` does not drop you into a standard `/bin/bash` shell—instead, the user's login shell is set to a custom program/script (such as `/usr/bin/showtext`) that prints ASCII art/text and immediately exits. In Linux and cloud security, restricted or non-standard login shells are used to limit interactive access, so resizing the terminal window (making it short/small enough to affect how the pager or display program behaves) or triggering an interactive pager/editor escape can let you break into an interactive shell before the program exits.

### 2. Objective
- Prevent the restricted display program from exiting immediately upon SSH login as `bandit26` so you obtain an interactive shell prompt.
- Read the password file for `bandit26` (typically under `/etc/bandit_pass/bandit26`) once you have an interactive shell.

### 3. Useful Commands
- Terminal window resizing (shrinking height/rows so output pauses in a pager)
- Interactive pager/editor commands (such as `v` in `more` or `:!sh` if an interactive editor/shell escape is available)
- `cat /etc/bandit_pass/bandit26`

### 4. Detailed Breakdown of Commands & Syntax
- Login shell (`/etc/passwd`): The shell binary executed automatically when a user logs in interactively over SSH. When this points to a script or wrapper instead of `/bin/sh` or `/bin/bash`, the session stays tied to that program's lifecycle.
- Terminal rows/height: Many text display tools or pagers check terminal dimensions (`LINES` / `SIGWINCH`). Making the terminal window very short before connecting can cause long output to pause in a pager rather than scrolling past and exiting immediately.
- `cat /etc/bandit_pass/bandit26`: Reads the password file for `bandit26` once an interactive shell is active.

### 5. Step-by-Step Application
1. Make your terminal window very short in height before connecting via SSH as `bandit26`:
   ssh bandit26@<host> -p <port>
2. If the output pauses inside a pager instead of exiting right away, open an interactive editor/shell if supported (for example, pressing `v` to launch `vi` and then running `:set shell=/bin/bash` followed by `:shell`), or spawn a shell once interactive control is gained.
3. Read the `bandit26` password file from the shell:
   cat /etc/bandit_pass/bandit26
## Level 26 → Level 27

### 1. Core Idea of the Level
In the previous level, you broke out of a non-interactive login program to reach a shell as `bandit26`. Here, inside the `bandit26` home directory, there is a setuid binary (such as `bandit27-do`) that executes a given command with `bandit27` privileges. In Linux privilege escalation and administration, setuid binaries running under a target user's effective UID allow authorized actions to run with that user's file access rights—such as reading a restricted password file under `/etc/bandit_pass/`.

### 2. Objective
- Locate and run the setuid binary in `bandit26`'s home directory to execute a command as `bandit27`.
- Read the password file for `bandit27` (typically `/etc/bandit_pass/bandit27`) using the binary's elevated privileges.

### 3. Useful Commands
- `ls -la`
- `./bandit27-do <command>`

### 4. Detailed Breakdown of Commands & Syntax
- `ls -la`: Lists files in the home directory with permissions, ownership, and size so you can confirm the setuid binary name and permissions (`-rwsr-x---`).
- `./bandit27-do <command>`: Runs the setuid executable in the current directory and passes `<command>` to be executed with `bandit27`'s effective user ID (`EUID`).

### 5. Step-by-Step Application
1. List the home directory contents to verify the setuid binary:
   ls -la
2. Run the binary to read the `bandit27` password file with `bandit27` privileges:
   ./bandit27-do cat /etc/bandit_pass/bandit27
## Level 27 → Level 28

### 1. Core Idea of the Level
In the previous level, you used a setuid binary to read a target user's password file. Here, there is a Git repository accessible in the home directory (or via a local/remote Git path) that holds project files—including where the next password is stored or tracked in repository history. In DevSecOps and cloud security, secrets committed to Git repositories or left in commit history are a common exposure risk even after files are edited or deleted later.

### 2. Objective
- Clone or inspect the Git repository in a temporary directory under `/tmp` and examine its files and commit history to find the `bandit28` password.
- Practice basic Git repository inspection commands safely without modifying the original repository.

### 3. Useful Commands
- `mktemp -d` (or `mkdir` inside `/tmp`) and `cd`
- `git clone <repo_path_or_url>`
- `git status`, `git log`, and `git show` / `git diff`

### 4. Detailed Breakdown of Commands & Syntax
- `mktemp -d`: Creates a clean temporary working directory under `/tmp` so cloning and inspecting the repository never touches read-only directories or leaves stray files behind.
- `git clone <target>`: Copies the Git repository (local path or remote URL) into a new local folder with its working tree and `.git` history.
- `git log`: Displays the commit history of the repository so you can see past changes and commit hashes.
- `git show <commit>` / `git diff`: Inspects changes introduced in specific commits or differences between commits/files.

### 5. Step-by-Step Application
1. Create a temporary directory under `/tmp` and move into it:
   mkdir /tmp/bandit28_repo && cd /tmp/bandit28_repo
2. Clone the repository into your temporary folder and enter the cloned directory:
   git clone <repo_path_or_url> && cd <repo_folder>
3. Inspect the files and commit history to locate the `bandit28` password:
   ls -la
   git log -p
4. Clean up your temporary directory when finished:
   cd ~ && rm -rf /tmp/bandit28_repo
## Level 28 → Level 29

### 1. Core Idea of the Level
In the previous level, you inspected a Git repository's files and commit history to find a password. Here, another Git repository is available, and while the files in the latest commit may look sanitized or placeholder-filled, earlier commits or branches/tags in the Git object history can still contain the real `bandit29` password. In security reviews and secret scanning, checking full commit history—not just the current working tree—is essential because `git commit` records snapshots across time.

### 2. Objective
- Clone the Git repository into a temporary directory under `/tmp` and review past commits/diffs to locate the `bandit29` password.
- Practice tracing historical changes in Git using `git log` and `git show` / `git diff`.

### 3. Useful Commands
- `mktemp -d` (or `mkdir` inside `/tmp`) and `cd`
- `git clone <repo_path_or_url>`
- `git log`, `git show <commit_hash>`, and `git diff <commit1> <commit2>`

### 4. Detailed Breakdown of Commands & Syntax
- `git clone <target>`: Clones the repository into a working directory inside `/tmp` so you can safely inspect branches, commits, and diffs.
- `git log`: Lists commits from newest to oldest along with their SHA hashes and commit messages.
- `git show <commit_hash>`: Shows the metadata and exact line-by-line patch/diff introduced by a specific commit.
- `git diff <commit1> <commit2>`: Compares the state of files between two commits or branches to highlight what changed.

### 5. Step-by-Step Application
1. Create a temporary directory under `/tmp` and clone the repository:
   mkdir /tmp/bandit29_repo && cd /tmp/bandit29_repo
   git clone <repo_path_or_url> && cd <repo_folder>
2. Check commit history and inspect diffs across commits to find the `bandit29` password:
   git log --oneline
   git log -p
3. Clean up your temporary directory when done:
   cd ~ && rm -rf /tmp/bandit29_repo
## Level 29 → Level 30

### 1. Core Idea of the Level
In the previous level, you examined commit history in a Git repository to find a password left in earlier commits. Here, the Git repository has **branches** (or tags/refs beyond the default branch) where development or test secrets were committed on a separate branch rather than sitting directly on the main branch. In version control and security auditing, inspecting all branches, tags, and refs—not just `HEAD`—ensures hidden or forgotten branches do not slip past review.

### 2. Objective
- Clone the Git repository into a temporary directory under `/tmp`, list all branches/refs, and inspect the target branch to retrieve the `bandit30` password.
- Practice working with Git branches using `git branch -a`, `git checkout` / `git switch`, and `git log`.

### 3. Useful Commands
- `mktemp -d` (or `mkdir` inside `/tmp`) and `cd`
- `git clone <repo_path_or_url>`
- `git branch -a`, `git tag`, and `git checkout <branch_name>` (or `git switch <branch_name>`)

### 4. Detailed Breakdown of Commands & Syntax
- `git branch -a`: Lists local and remote-tracking branches in the cloned repository so you can spot non-default branches.
- `git tag`: Lists any tags pointing to specific commits in the repository.
- `git checkout <branch_name>` / `git switch <branch_name>`: Switches your working tree to the specified branch so you can inspect its files and commit history.

### 5. Step-by-Step Application
1. Create a temporary directory under `/tmp` and clone the repository:
   mkdir /tmp/bandit30_repo && cd /tmp/bandit30_repo
   git clone <repo_path_or_url> && cd <repo_folder>
2. List all branches and tags, switch to any non-default branch found, and inspect its files/history:
   git branch -a
   git tag
   git checkout <branch_name>
   ls -la && git log -p
3. Clean up your temporary directory when finished:
   cd ~ && rm -rf /tmp/bandit30_repo
## Level 30 → Level 31

### 1. Core Idea of the Level
In the previous level, you checked branches in a Git repository to find a password. Here, the Git repository contains a **Git tag** pointing to a specific commit where the password for `bandit31` is stored. In Git workflows and release auditing, annotated or lightweight tags often mark specific releases or checkpoints—meaning checking tags alongside branches and commit logs is essential during repository inspection.

### 2. Objective
- Clone the Git repository into a temporary directory under `/tmp`, list available Git tags, and inspect the tagged commit or file to obtain the `bandit31` password.
- Practice working with Git tags using `git tag` and `git show <tag_name>`.

### 3. Useful Commands
- `mktemp -d` (or `mkdir` inside `/tmp`) and `cd`
- `git clone <repo_path_or_url>`
- `git tag` and `git show <tag_name>`

### 4. Detailed Breakdown of Commands & Syntax
- `git tag`: Displays all tags defined in the repository.
- `git show <tag_name>`: Shows details about the specified tag (including tag metadata if annotated) along with the commit and changes it references.

### 5. Step-by-Step Application
1. Create a temporary directory under `/tmp` and clone the repository:
   mkdir /tmp/bandit31_repo && cd /tmp/bandit31_repo
   git clone <repo_path_or_url> && cd <repo_folder>
2. List all tags and inspect the tagged commit/content to find the `bandit31` password:
   git tag
   git show <tag_name>
3. Clean up your temporary directory when done:
   cd ~ && rm -rf /tmp/bandit31_repo
## Level 31 → Level 32

### 1. Core Idea of the Level
In the previous level, you inspected a Git tag to retrieve a password. Here, you have access to a Git repository containing instructions (such as a `README.md`) telling you to create/commit a specific file with specific contents to the repository—and when you push that commit to the remote Git repository, a server-side hook or receiver script processes your push and returns the password for `bandit32`. In Git and DevSecOps, push hooks and repository automation validate or react to incoming commits before or after accepting changes.

### 2. Objective
- Clone the repository into a temporary directory under `/tmp`, follow the repository instructions to add and commit the required file, and push the changes to receive the `bandit32` password.
- Practice staging, committing, and pushing changes with `git add`, `git commit`, and `git push`.

### 3. Useful Commands
- `mktemp -d` (or `mkdir` inside `/tmp`) and `cd`
- `git clone <repo_path_or_url>`
- `cat README.md` (or inspect repository files first)
- `git add`, `git commit -m "<message>"`, and `git push`

### 4. Detailed Breakdown of Commands & Syntax
- `git add <file>`: Stages changes from the working directory into the Git index/staging area so they are included in the next commit.
- `git commit -m "<message>"`: Records the staged snapshot permanently in your local Git history with a descriptive commit message.
- `git push`: Sends local commits/branches to the configured remote repository (such as `origin`), triggering any remote hooks or output messages returned by the server.

### 5. Step-by-Step Application
1. Create a temporary directory under `/tmp`, clone the repository, and read its instructions:
   mkdir /tmp/bandit32_repo && cd /tmp/bandit32_repo
   git clone <repo_path_or_url> && cd <repo_folder>
   cat README.md
2. Create the file with the exact required content, stage it, commit it, and push to the remote:
   # Create the required file according to the repository instructions
   git add <filename>
   git commit -m "Add required file"
   git push
3. Clean up your temporary directory when finished:
   cd ~ && rm -rf /tmp/bandit32_repo
## Level 32 → Level 33

### 1. Core Idea of the Level
In the previous level, you pushed a commit to a Git repository to trigger a remote response. Here, logging in via SSH as `bandit33` places you into a restricted uppercase-only shell wrapper (such as `uppershell`) that converts lowercase letters you type into uppercase before executing commands—meaning `/bin/sh` or `/bin/bash` cannot be typed directly in lowercase, whereas **shell special parameters** like `$0` (the current shell/program name) or environment/positional variables are not lowercased away and can invoke a shell. In security testing and restricted-environment hardening, understanding how input filters interact with shell expansion is a key takeaway.

### 2. Objective
- Bypass the uppercase transformation restriction to spawn a standard interactive shell as `bandit33`.
- Read the password file for `bandit33` (typically `/etc/bandit_pass/bandit33`) once inside a regular shell.

### 3. Useful Commands
- `$0` (current shell/process argument 0)
- `cat /etc/bandit_pass/bandit33`

### 4. Detailed Breakdown of Commands & Syntax
- `$0`: A shell special parameter that expands to the name of the current shell or command being executed (often `/bin/sh` or the invoked shell path), allowing execution without typing lowercase letters in a command name.
- `cat /etc/bandit_pass/bandit33`: Reads the `bandit33` password file once you have an unrestricted shell prompt.

### 5. Step-by-Step Application
1. Connect via SSH as `bandit33`:
   ssh bandit33@<host> -p <port>
2. Inside the restricted uppercase shell, invoke `$0` to drop into a standard shell:
   $0
3. Read the `bandit33` password file from the new shell:
   cat /etc/bandit_pass/bandit33
## Level 33 → Level 34

### 1. Core Idea of the Level
In the previous level, you bypassed an uppercase-only shell wrapper to read a password file. Here, logging in via SSH as `bandit34` presents a final message/file (such as `README.txt` in the home directory) noting that there is no next level (`bandit35`) in this wargame—and that `bandit34` is the final Bandit level. Wrapping up a wargame track cleanly by documenting your methodology, lessons learned, and tools practiced turns hands-on exercises into lasting portfolio notes.

### 2. Objective
- Confirm the final level status on `bandit34` and verify your documentation/notes for the completed Bandit levels.
- Summarize key Linux, networking, Git, and security fundamentals practiced across the series.

### 3. Useful Commands
- `ls -la`
- `cat README.txt`

### 4. Detailed Breakdown of Commands & Syntax
- `ls -la`: Lists files in `bandit34`'s home directory so you can check any final message or note present.
- `cat README.txt`: Reads the final informational file in the home directory to confirm the end of the Bandit challenge track.

### 5. Step-by-Step Application
1. List the files in the `bandit34` home directory and read the informational file:
   ls -la
   cat README.txt
   ---

## Key Takeaways & Wrap-Up

Completing the **OverTheWire Bandit** wargame builds practical muscle memory across core Linux and security fundamentals:

- **Command-Line & Text Processing:** Navigating directories, handling unusual filenames/permissions, searching files, sorting/filtering streams, and working with encodings (`Base64`, `ROT13`, hex dumps, and compressed archives).
- **Networking & Encryption:** Connecting over SSH (including private-key authentication), interacting with TCP sockets and SSL/TLS endpoints, and scanning local port ranges.
- **Permissions, Automation & Version Control:** Understanding SUID binaries, restricted shells, scheduled tasks (`cron`), and inspecting Git repositories, commit history, branches, tags, and hooks.

> **Security Note:** This documentation focuses strictly on methodology, commands, and concepts for educational and reference purposes—no passwords, private keys, or sensitive credentials are stored here.

This write-up is part of an ongoing hands-on learning track in **Cloud Security & Cybersecurity**—continuing with practical labs, cloud environments, and real-world security workflows.
