# Git Worktrees – Practical Cheat Sheet

## Final Expected Structure

```
git-worktree-tutorial/
├── demo-main/        # main / master branch
│   └── app.py
└── demo-feature/     # feature/add-greeting branch
    └── app.py
```

---

## 1. Create main repo (once)

```bash
mkdir demo-main
cd demo-main
git init

cat > app.py <<'EOF'
def main():
    print("Hello from MAIN")

if __name__ == "__main__":
    main()
EOF

git add app.py
git commit -m "Initial commit on main"
cd ..
```

---

## 2. Create a feature worktree (recommended, safe way)

Run this from the parent folder:

```bash
git -C demo-main worktree add -b feature/add-greeting "$(pwd)/demo-feature"
```

- Creates the branch
- Creates the worktree
- Cannot nest (absolute path)

---

## 3. Verify worktrees (source of truth)

```bash
git -C demo-main worktree list
```

**Expected output:**

| Folder | Branch |
|--------|--------|
| `demo-main` | `master` / `main` |
| `demo-feature` | `feature/add-greeting` |

---

## 4. Check which branch each folder is on

```bash
git -C demo-main branch --show-current
git -C demo-feature branch --show-current
```

---

## 5. Modify code ONLY in the feature worktree

```bash
cat > demo-feature/app.py <<'EOF'
def main():
    print("Hello from FEATURE")
    print("Feature-only change")

if __name__ == "__main__":
    main()
EOF
```

Run both to compare:

```bash
python demo-main/app.py
python demo-feature/app.py
```

---

## 6. Commit feature changes

```bash
git -C demo-feature add app.py
git -C demo-feature commit -m "Feature: change greeting"
```

---

## 7. Merge feature into main (no switching, no stashing)

```bash
git -C demo-main merge feature/add-greeting
```

Verify:

```bash
python demo-main/app.py
```

---

## 8. Remove a worktree after merging (optional)

```bash
git -C demo-main worktree remove demo-feature
rm -rf demo-feature
git -C demo-main worktree prune
```

---

## Cleanup commands (when things get weird)

Delete leftover folders:

```bash
rm -rf demo-feature demo-main/demo-feature
```

Tell Git to forget stale worktrees:

```bash
git -C demo-main worktree prune
```

Delete a branch:

```bash
git -C demo-main branch -D feature/add-greeting
```

---

## Golden Rules

| Rule | Meaning |
|------|---------|
| Worktrees are siblings, not nested | Don't create worktrees inside other worktrees |
| Branches ≠ folders | A branch can exist without a worktree |
| `-C` → where the repo is | Points Git to the repository |
| Path argument → where the folder is created | The destination for the worktree |
| Use absolute paths when unsure | Avoids nesting mistakes |
| One branch ↔ one worktree (always) | A branch can only be checked out in one worktree |

---

## When Worktrees Are Worth It

**Good use cases:**
- Parallel feature work
- Hotfix while feature is half-done
- Reviewing PRs locally
- Experiments you don't want to stash

**Overkill for:**
- Tiny repos
- If you're still shaky with branches
