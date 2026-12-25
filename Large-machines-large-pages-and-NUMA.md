<!-- Generated from help.md by website/wiki.py. Changes made here are overwritten. -->

[Deutsch](https://github.com/silitho/SiCE/wiki/Große-Rechner-große-Speicherseiten-und-NUMA)

- **`Large Pages`** (default on): the hash table asks for large memory pages, which saves
  address translation and makes big tables faster (about 15–20 % more nodes per second with
  1 GB hash in a test on Linux). Linux uses transparent huge pages (unless they are set to
  `never`); Windows needs the right "Lock pages in memory" for the user (Local Security
  Policy), otherwise normal pages are used; macOS uses normal pages. After setting the option
  SiCE reports `info string large pages: on|off`.
- **`NumaPolicy`** (default `auto`): on machines with several NUMA nodes (multi-socket servers,
  some large AMD processors) each search thread is bound to a node in turn, and the hash table
  is cleared by the bound threads, so that its memory is spread over the nodes. With one node
  (normal desktops, all Macs) nothing changes. `none` switches the binding off. SiCE reports
  `info string numa: <n> node(s), binding on|off`.
