<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Dauerhafte-Hashtabelle)

For long analyses and correspondence games the hash table can be kept on disk:
`setoption name Hash File value <file>`, then `setoption name Save Hash to File` after the
analysis, and later `setoption name Load Hash from File` to continue where you stopped. The
file has the size of the hash table (`Hash` MB); loading takes that size over. SiCE answers
`info string hash saved: …` / `info string hash loaded: …` or an `info string error: …`.
`Never Clear Hash` keeps the table across `ucinewgame`. A hash file only fits SiCE builds on
machines with the same byte order; other files are rejected.
