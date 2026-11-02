---
name: memory-hygiene
description: Read and write the Biotech Influencer project memory folder safely (versioned, hash-checked, ACL'd).
---
1. Read the project index, then /mnt/project-files/memory/README.md, then grep only the topic file you need.
2. Search decisions.md before asking Mase anything; it may already be answered.
3. Write only with `python3 /mnt/project-files/memory/tools/memsave.py`: take `hash FILE`, draft in scratch, `save FILE --base H --draft D --agent "thread: <title>" --reason "<why>" --link "<message or PR>"`.
4. Exit 3 (STALE): re-read, redraft against the new text, re-hash, retry. Never reuse the old draft.
5. Exit 4 (DENIED): you are not a writer. Use scratch/<your-slug>/ or `propose FILE` (text on stdin).
6. Add a fact the turn you learn it, with UTC date and who decided. No secrets. Detail in topic files, never in the index.
7. Never call update_memory; only Mase and the coordinator write the index.
