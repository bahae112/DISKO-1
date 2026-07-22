```markdown
# DISKO 1

| **Challenge**  | DISKO 1                      |
| -------------- | ---------------------------- |
| **Event**      | picoCTF (unknown year)       |
| **Category**   | Forensics                    |
| **Difficulty** | Easy (1 pt)                  |
| **Author**     | Darkraicg492                 |

---

## Challenge Description

> Can you find the flag in this disk image?
>
> Download the disk image [here](https://artifacts.picoctf.net/c/538/disko-1.dd.gz).

---

## Hints

> 1. Maybe Strings could help? If only there was a way to do that?

---

## Initial Analysis

We are given a compressed disk image file: `disko-1.dd.gz`. A disk image (`dd` file) may contain raw data, including files, partitions, or other binary content. The hint points towards using the `strings` tool to extract human‑readable text from the binary blob.

First, we download and decompress the file:

```bash
$ wget https://artifacts.picoctf.net/c/538/disko-1.dd.gz
$ gunzip disko-1.dd.gz
```

After decompression, we have `disko-1.dd`. The `strings` command extracts sequences of printable characters from binary files, which can reveal hidden messages or flags.

---

## Extracting the Flag

We run `strings` on the disk image and pipe the output to `grep` to search for the flag format:

```bash
$ strings disko-1.dd | grep -i "picoCTF{"
picoCTF{1t5_ju5t_4_5tr1n9_e3408eef}
```

The flag is immediately found.

---

## Flag

```text
picoCTF{1t5_ju5t_4_5tr1n9_e3408eef}
```

---

## Exploitation Chain

```text
Download disko-1.dd.gz
         │
         ▼
gunzip → disko-1.dd
         │
         ▼
Run strings on the disk image
         │
         ▼
grep for "picoCTF{"
         │
         ▼
Retrieve the flag
```

---

## Lessons Learned

- Disk images often contain plaintext data that can be extracted using `strings`.
- The `strings` command is a simple yet powerful tool for forensic analysis.
- Compressed files must be decompressed before further examination.
- Grepping for known patterns (e.g., flag format) can quickly locate the desired information.
- This challenge demonstrates the value of basic command‑line utilities in CTF forensics.

---


## References

- [`strings` manual](https://linux.die.net/man/1/strings)
- [`gunzip` manual](https://linux.die.net/man/1/gunzip)
```
