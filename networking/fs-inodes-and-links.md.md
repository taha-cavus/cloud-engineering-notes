# Inodes, Hard Links & Soft Links

## How Inodes Work
Linux doesn't track files by their names; it tracks them by **inode numbers** (index nodes).
- An **inode** stores metadata: permissions, owner, group, file size, timestamps, and pointers to the actual data blocks on disk.
- A **filename** is just a human-readable pointer mapped to an inode number inside a directory.

```bash
# View inode numbers in the first column
ls -li

# Inspect full inode metadata and link count
stat target-file.txt
```

## Hard Links vs. Soft (Symbolic) Links

```bash
# Create a hard link (no flags)
ln original.txt hardlink.txt

# Create a soft / symbolic link (-s flag)
ln -s /path/to/original.txt softlink.txt
```

| Feature | Hard Link (`ln`) | Soft Link (`ln -s`) |
| :--- | :--- | :--- |
| **Inode Number** | **Same** inode as the original file. | **Different** (has its own inode). |
| **What it points to** | Directly to the underlying data blocks. | To the **path/name** of the target file. |
| **If original is deleted** | Data survives. File stays accessible until link count hits `0`. | **Breaks** (becomes a dangling/broken link). |
| **Across partitions/disks** | **No** (inodes are unique per filesystem). | **Yes** (works across different filesystems). |
| **Directories** | **No** (not allowed for users). | **Yes** (very common for configs and apps). |

## Gotchas
- Always use **full (absolute) paths** when creating soft links (`ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app`). If you use a relative path from the wrong directory, the link will break immediately.
- In `ls -l`, the number right after the permissions (`-rw-r--r--. 2 root root`) is the **hard link count**. For regular files it starts at `1`. When you create a hard link, both files show `2`.