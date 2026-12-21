# open-deleted-files

A small, read-only Python utility for finding deleted files that still occupy disk space on Linux.

If `rm` removes a file while a process still has it open, `du` can no longer see the file, but its allocated blocks may still be counted by `df`. The storage can be reclaimed when the last reference to the file is released.

`lsof -nP +L1` is a useful first check. This utility goes a step further: it counts each file once, even when several processes or descriptors hold it open, and limits the scan to the selected filesystem.

## Requirements

- Linux with a mounted `/proc` filesystem.
- Python 3.6 or later (standard library only).
- Sufficient permissions to inspect process file descriptors. Run with elevated privileges if appropriate.

## Usage

Clone the repository and specify any existing path on the filesystem you want to inspect:

```bash
git clone https://github.com/SingularVector/open-deleted-files.git
cd open-deleted-files
sudo python3 open-deleted-files.py /var/log
```

The path selects the filesystem, not a directory tree. If `/var/log` shares the root filesystem, the scan includes matching files anywhere on that filesystem.

Example output (illustrative):

```text
ALLOCATED_BYTES  FILE_BYTES  DEVICE    INODE  PIDS  PATH
       33554432    33554432  253:0  17812946  17734,17759  '/var/log/demo.log (deleted)'
```

Here, two processes hold the same 32 MiB file open. It appears once, not twice.

- **ALLOCATED_BYTES**: allocated blocks expressed in bytes, used for sorting.
- **FILE_BYTES**: the logical file size, which can differ from the allocated size.
- **DEVICE and INODE**: identify the file on its filesystem.
- **PIDS and PATH**: visible process IDs and the observed file name.

## Limitations

The script scans regular files with no remaining hard links through `/proc/<pid>/fd`. A file held only by a memory mapping may not appear. Processes and descriptors can change while the scan is running, so the output is a point-in-time observation, not a guaranteed measure of recoverable disk space.

An access-denied message indicates a partial scan. The exit status is `0` for a completed scan (including no matches), `1` for a partial scan, or `2` for usage or scan errors.

The tool does not delete files, close descriptors or stop processes. Once you identify the holder, consult the affected service's normal log rotation or reopening procedure.

## Further reading

[SingularVector — Linux troubleshooting](https://singularvector.github.io/)

The lab walkthrough, *I Deleted a Large Log. Why Is the Disk Still Full?*, is scheduled for publication on December 30, 2026.

## License

MIT. See [LICENSE](LICENSE).
