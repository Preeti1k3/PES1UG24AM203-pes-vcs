# PES-VCS — Version Control System Lab Report

**Name:** Preeti K  
**SRN:** PES1UG24AM203  
**Repository:** PES1UG24AM203-pes-vcs  

---

## Table of Contents
- Phase 1 — Object Storage  
- Phase 2 — Tree Objects  
- Phase 3 — Index / Staging Area  
- Phase 4 — Commits and History  
- Integration Test  
- Analysis Questions — Branching  
- Analysis Questions — Garbage Collection  

---

# Phase 1 — Object Storage

### Concept
Implements content-addressable storage using SHA-256 hashing.  
Each file (blob) is stored based on its hash, ensuring deduplication and integrity.

### Key Features
- SHA-256 hashing of file contents
- Sharded object storage (`.pes/objects/xx/yy...`)
- Supports blob creation and retrieval

### Screenshot 1A — ./test_objects passing
1A

### Screenshot 1B — Object directory structure
1B

---

# Phase 2 — Tree Objects

### Concept
Tree objects represent directories in the repository.  
They map filenames → blob/tree hashes.

### Key Features
- Recursive directory structure
- Mode tracking (100644, 040000, etc.)
- Deterministic serialization

### Screenshot 2A — ./test_tree passing
2A

### Screenshot 2B — Raw tree object
2B

---

# Phase 3 — Index / Staging Area

### Concept
The index acts as a staging area between working directory and repository.

### Key Features
- Tracks staged files
- Stores metadata (mode, hash, size, timestamp)
- Supports add and status operations

### Screenshot 3A — add + status flow
3A

### Screenshot 3B — .pes/index file
3B

---

# Phase 4 — Commits and History

### Concept
Commits capture snapshots of the repository using trees and parent links.

### Key Features
- Commit stores tree hash
- Tracks parent commit
- Stores author + timestamp + message
- HEAD updates after commit

### Screenshot 4A — commit log output
4A

### Screenshot 4B — object growth
4B

### Screenshot 4C — HEAD and branch pointer
4C

---

# Integration Test

### Description
End-to-end validation of full VCS pipeline:
- init
- add
- commit
- log

### Screenshot — Integration test result
Integration

---

# Analysis Questions — Branching

## Q5.1 — Implementing `pes checkout <branch>`

A branch is simply a file storing a commit hash.

### Steps:
1. Read `.pes/refs/heads/<branch>` for commit hash  
2. Load commit → extract tree  
3. Rebuild working directory recursively:
   - Create files from blobs  
   - Create directories from trees  
4. Update `.pes/HEAD`:

ref: refs/heads/<branch>


### Why it is complex:
- Must overwrite working directory safely
- Must delete files not in target snapshot
- Requires recursive tree traversal
- Must ensure consistency between index and filesystem

---

## Q5.2 — Detecting dirty working directory

To prevent data loss during checkout:

### Method:
For each tracked file:
- Compare working directory file hash vs index hash  
- Compare index hash vs target branch tree hash  

### Conflict condition:
If file differs in BOTH:
- working directory AND target branch → ❌ conflict

### Result:
Abort checkout if conflicts exist.

---

## Q5.3 — Detached HEAD

### Meaning:
HEAD directly points to commit hash instead of branch.

### Behavior:
- Commits still work normally
- But no branch reference updates
- Commits become orphaned

### Recovery:
Create branch manually:

echo "<commit-hash>" > .pes/refs/heads/recover


Then checkout branch.

---

# Analysis Questions — Garbage Collection

## Q6.1 — Finding unreachable objects

### Algorithm (Mark and Sweep):

1. Start from all branch heads  
2. Traverse commits via parent links  
3. Mark commits, trees, blobs as reachable  
4. Delete unmarked objects  

### Data structure:
- HashSet for visited objects  

### Estimate:
- ~100,000 commits  
- ~300,000 blobs  
- ~100,000 trees  
→ ~500,000 total objects

---

## Q6.2 — GC Race Condition

### Problem:
- Commit creates objects
- GC runs before HEAD update
- GC deletes newly created objects
- Commit references missing objects → corruption

### Solution:
- Use locking during GC
- Atomic writes for objects
- Ensure commit completes before GC starts
- Git uses safe reachability snapshots

---

# Submission Notes
- All phases implemented successfully
- All required screenshots included
- Integration test passed
- Analysis questions completed


