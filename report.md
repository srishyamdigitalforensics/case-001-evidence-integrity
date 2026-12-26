# CASE-001: Can I prove my copy is identical to the original?

**Date:** 25-26 December 2026
**Examiner:** Sri Shyam
**Tools:** macOS Terminal with `shasum -a 256` (SHA-256), Finder, TextEdit

## 1. Question
Can I prove that a copy of a file is exactly the same as the original, and will a very small change be detected?

## 2. Evidence
Two practice files that I made myself. They contain no real people's data.
- `First case 001.txt`: a plain text file (25 bytes)
- `First case 001.pdf`: made from the text file with TextEdit, File, Export as PDF

Folders: `Original` (never changed), `working-copy`, `Notes`.

## 3. Steps
1. Made the case folder CASE-001 with Original, working-copy and Notes.
2. Created the two files and saved them in Original.
3. Ran `shasum -a 256 *` in Original and saved the result in Notes/hashes.txt.
4. Copied both files into working-copy (Cmd+C, Cmd+V) and ran the same command.
5. Rename test: added an "x" to the file name of the text copy and ran the command again.
6. Tamper test: added one letter inside the text copy, saved it and ran the command again.

## 4. Findings
| File | Original hash | Copy hash | Match |
|---|---|---|---|
| First case 001.pdf | fa9ae8d3167cc3417c00123671a093845174fcc195109c491f62cae447253bce | fa9ae8d3167cc3417c00123671a093845174fcc195109c491f62cae447253bce | Yes |
| First case 001.txt | b76eb1e641d5eb7006de18234ddda5df3560d45ee93f846c7b91d9d7eee48490 | b76eb1e641d5eb7006de18234ddda5df3560d45ee93f846c7b91d9d7eee48490 | Yes |

## 5. Extra tests
- **Rename test:** after I changed only the file name, the hash stayed `b76eb1e6...`. A hash depends on what is inside the file, not on its name.
- **Tamper test:** after I added one letter inside the text copy, the hash changed to `0d40f85ffeecbe027513f775bca210a44242c9c786bbec4e639c831d642e2f1c`. It is completely different. The PDF hash did not change.

## 6. Conclusion
Both copies had exactly the same hash as the originals, so I can show that the copies are identical. A change of one letter gave a completely different hash, so any change to a file can be detected.

## 7. Limits
- A hash only shows that a file did not change after I hashed it. It does not show who made the file or when.
- I hashed the files after I created them, so I cannot prove what happened before that.
- These are practice files that I made myself, not real evidence.
- By mistake I ran the save command once inside working-copy, so Notes/hashes.txt was overwritten with the copy's hashes. The text was the same because the copies matched the originals.
- The times in the log are approximate. I took them from the times of my screenshots.

## 8. Chain-of-custody log
| Date and time | Action | Done by | File | SHA-256 |
|---|---|---|---|---|
| 25 Dec 2026, 11:31 PM | Created test file in Original | Sri Shyam | First case 001.txt | - |
| 25 Dec 2026, about 11:45 PM | Hashed the originals | Sri Shyam | both files | see section 4 |
| 25 Dec 2026, about 11:52 PM | Copied to working-copy and hashed | Sri Shyam | both files | see section 4 |
| 25 Dec 2026, about 11:59 PM | Renamed the text copy (added x) and hashed | Sri Shyam | First case 001x.txt | b76eb1e6... (unchanged) |
| 26 Dec 2026, about 12:02 AM | Changed one letter in the copy and hashed | Sri Shyam | First case 001x.txt | 0d40f85f... |
