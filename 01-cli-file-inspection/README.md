# Lab 01: Linux CLI & File Inspection

## What I Practiced
- `ls -la` — show hidden dot-files and read permissions/ownership
- `cat ./-` — open a file starting with a dash using current-directory `./`
- `cat "./file name"` — wrap filenames with spaces in double quotes
- `file ./*` — check whether files are ASCII text or binary data
- `find` — locate files by exact byte size (`-size 1033c`) and owner/group (`2>/dev/null` to hide errors)
- `grep`, `sort | uniq -u`, `strings` — filter keywords, find unique lines, and extract readable text from binaries

