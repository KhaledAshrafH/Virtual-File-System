<div align="center">

<img src="assets/Virtual-File-System-cover-rounded.png" alt="Virtual File System cover" width="100%" />

# Virtual File System

**A 100-block virtual disk in pure Java: a folder tree on top of contiguous, linked or indexed allocation, saved to plain-text files between runs, with users, logins and per-folder create/delete rights.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/virtual-file-system"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Virtual-File-System/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Virtual File System** simulates how an operating system stores files on a disk. The disk is **100 blocks**. On top of it sits a real **folder tree** (`root/docs/report.pdf`), and you pick how file blocks are laid out when the program starts: **contiguous**, **linked** or **indexed** allocation. Everything you create is **saved to a plain-text file** and rebuilt on the next run.

**Version 2** adds a **protection layer**: an `admin`, user accounts with passwords, a `login` command, and per-folder **create/delete rights** that the admin grants.

| | |
|---|---|
| 💽 **Disk** | 100 blocks; a file of size *n* takes *n* blocks (*n* + 1 with indexed allocation) |
| 🧱 **Allocation** | Contiguous (first fit) · Linked · Indexed, chosen from a menu at start-up |
| 🌳 **Structure** | Folders and files of any depth under `root` |
| 💾 **Persistence** | `ContiguousAllocation.vfs`, `LinkedAllocation.vfs`, `IndexedAllocation.vfs` |
| 🔐 **Protection** (V2) | Users, passwords, `login`, `Grant` rights per folder, saved in `user.txt` and `capabilities.txt` |
| 📦 **Dependencies** | None: plain Java |

## 🧱 Three Ways to Store a File

The same session (`readme.txt` of 4 blocks, `docs/report.pdf` of 6, `notes.txt` of 3) was run once with each method. These are the real block numbers from the saved `.vfs` files:

<p align="center">
  <img src="assets/disk-maps.png" alt="Block maps of the 100-block disk: contiguous stores the files in blocks 0–12, linked scatters them as chains of random blocks, indexed adds one index block per file that lists its data blocks" width="100%" />
</p>

| | Contiguous | Linked | Indexed |
|---|---|---|---|
| **How blocks are chosen** | The **first** free run that is long enough | Random free blocks (`Collections.shuffle`) | Random free blocks, plus one **index block** |
| **What is stored per file** | Start block and size | Start, end, and each `block → next` link | Index block and the list of data blocks |
| **Saved line(s)** | `root/readme.txt 0 4` | `root/readme.txt 93 74` · `93 99` · `99 47` · `47 74` · `74 nil` | `root/readme.txt 96` · `72 24 5 98` |
| **Blocks for these 3 files** | 13 | 13 | 16 |
| **Trade-off** | Fast, but needs one hole big enough (external fragmentation) | Any free block works, but reading means following the chain | Direct access to any block, at the cost of an extra block per file |

## 🔄 How It Works

```mermaid
flowchart LR
    A[Start] --> B[Load users and rights<br/>user.txt · capabilities.txt]
    B --> C{Choose allocation<br/>1 · 2 · 3}
    C --> D[Rebuild the tree<br/>from the method's .vfs file]
    D --> E[Command prompt >]
    E --> F{Allowed?<br/>admin, or a grant<br/>on the parent folder}
    F -- yes --> G[Directory tree<br/>+ FileAllocation]
    F -- no --> H[You don't allow do this]
    G --> I[Allocate or free blocks]
    I --> J[Append to or remove from<br/>the .vfs file]
    J --> E
```

- **`Directory`** holds files and subfolders, resolves paths such as `root/docs/notes`, and prints the tree.
- **`FileAllocation`** is the interface each method implements: `allocateFile`, `deAllocateFile`, and the free/used block counts.
- **`DiskDataControl`** appends, removes and reads the lines of the save files.
- **`Protection`** and **`User`** keep the accounts and a `path → access` map per user.

## ⌨️ Commands

Commands are case-insensitive. Paths always start with `root` and use `/`. Sizes are in blocks.

| Command | What it does | Who can run it |
|---|---|---|
| `CreateFile root/docs/report.pdf 6` | Creates a file and allocates its blocks. The name needs an extension. | Admin, or a user with `10`/`11` on `root/docs` |
| `CreateFolder root/docs/notes` | Creates a folder | Admin, or a user with `10`/`11` on `root/docs` |
| `DeleteFile root/docs/report.pdf` | Deletes a file and frees its blocks | Admin, or a user with `01`/`11` on `root/docs` |
| `DeleteFolder root/docs` | Deletes a folder, everything inside it, and frees their blocks | Admin, or a user with `01`/`11` on `root` |
| `DisplayDiskStructure` | Prints the folder tree | Everyone |
| `DisplayDiskStatus` | Prints free and allocated block counts and lists every block | Everyone |
| `CUser sara pass123` | Creates a user | Admin |
| `Grant sara root/docs 11` | Gives a user rights on one folder: `10` create, `01` delete, `11` both | Admin |
| `Login sara pass123` | Switches to another user (`admin` / `admin` switches back) | Everyone |
| `TellUser` | Prints the current user | Everyone |
| `help` · `exit` | Lists the commands · asks `yes/no` and quits | Everyone |

Version 1 has the same file and folder commands without the protection commands.

## 🖥️ Example Session

Contiguous allocation on an empty disk:

```text
>CreateFolder root/docs
>Folder Created Successfully
>CreateFile root/readme.txt 10
>File Created Successfully
>CreateFile root/docs/report.pdf 25
>File Created Successfully
>CreateFile root/big.iso 80
>Not Found Space Enough
>DisplayDiskStructure
>-root
    -readme.txt
    -docs
        -report.pdf
>DeleteFile root/readme.txt
>File Deleted Successfully
>CreateFile root/small.txt 4
>File Created Successfully          ← first fit: blocks 0–3, in the hole readme.txt left
>DisplayDiskStatus
>Empty space: 71
>Allocated space: 29
```

And the protection layer, logged in as `admin` at start-up:

```text
>CUser sara pass123
>User added Successfully
>Grant sara root/shared 10
User Granted Successfully
>Login sara pass123
>You are successfully logged in.
>CreateFile root/shared/plan.txt 5
>File Created Successfully
>CreateFile root/private/secret.txt 5
You don't allow do this
>DeleteFile root/shared/plan.txt
You don't allow do this             ← 10 allows create only
>CUser omar x
>You don't Allow to use this command
```

Users and grants are still there after a restart.

## 💾 Save Files

Each method has its own file in `DataBase/`. Folders are one line each, and files use the formats shown in the table above. On start-up the program reads the file, rebuilds the tree and the block map, and writes the file again. Each command then appends or removes lines.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 8+ (no external libraries); tested on JDK 21 |
| **Interface** | Interactive command shell |
| **Allocation** | Contiguous (first fit), Linked (chained random blocks), Indexed (index block + data blocks) |
| **Storage** | One plain-text `.vfs` file per allocation method, `user.txt` and `capabilities.txt` for the protection layer |
| **Protection** | Admin and users with passwords, Per-folder capabilities: create (`10`), delete (`01`), both (`11`) |

## 📁 Project Structure

```text
Virtual-File-System
├── Version 1/                              # file system only
│   ├── src/                                # same packages as below, without Protection and User
│   └── DataBase/                           # sample .vfs files
├── Version 2 (With Protection)/
│   ├── src/
│   │   ├── main.java                       # start-up menu, loading, command loop, permission checks
│   │   ├── FileSystemStructure/
│   │   │   ├── Directory.java              # folder tree: create, delete, find path, print, disk status
│   │   │   └── VirtualFile.java            # name, path, size, start and end block
│   │   ├── AllocationMethods/
│   │   │   ├── FileAllocation.java         # interface
│   │   │   ├── ContiguousAllocation.java
│   │   │   ├── LinkedAllocation.java
│   │   │   └── IndexedAllocation.java
│   │   └── SystemControl/
│   │       ├── CommandsConverter.java      # splits a command into operation, path and size
│   │       ├── DiskDataControl.java        # read, append and remove lines in the save files
│   │       ├── Protection.java             # create user, login, grant, save rights
│   │       └── User.java                   # username, password, path → access map
│   ├── DataBase/                           # sample .vfs files, user.txt, capabilities.txt
│   ├── *.vfs                               # older copies of the save files (not read by the code)
│   └── out/                                # compiled classes (committed)
└── LICENSE.md
```

## 🚀 Getting Started

**Prerequisites:** JDK 8 or newer.

```bash
git clone https://github.com/KhaledAshrafH/Virtual-File-System.git
cd "Virtual-File-System/Version 2 (With Protection)"
perl -pi -e 's#C:\\\\Users\\\\Eng Khaled\\\\VFS_V2\\\\DataBase\\\\#DataBase/#g' src/*.java src/*/*.java
javac -d bin src/*.java src/*/*.java
java -cp bin main
```

The `perl` line points the save files at the local `DataBase/` folder, which works on Windows, Linux and macOS. On Windows without Perl, replace `C:\\Users\\Eng Khaled\\VFS_V2\\DataBase\\` with `DataBase/` in the 8 places it appears in `main.java`, `Protection.java` and `DiskDataControl.java`.

Then choose `1`, `2` or `3` and type `help`. The sample `DataBase/` already holds a few folders and files for each method. For Version 1, use the folder `Version 1` and `VFS` instead of `VFS_V2` in the `perl` line.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
