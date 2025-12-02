---

## 🚀 Setup Awal

**Konfigurasi identitas**
```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@example.com"
```

**Cek konfigurasi**
```bash
git config --list
```

---

## 📦 Membuat & Clone Repository

| Command | Fungsi |
|---------|--------|
| `git init` | Buat repo baru di folder saat ini |
| `git clone <url>` | Clone repo dari remote |
| `git clone <url> <folder>` | Clone ke folder tertentu |

**Contoh:**
```bash
git clone https://github.com/username/repo.git
```

---

## 📊 Cek Status & History

| Command | Fungsi |
|---------|--------|
| `git status` | Lihat status file |
| `git status -s` | Status singkat |
| `git log` | Lihat history commit |
| `git log --oneline` | History dalam 1 baris |
| `git log --oneline --graph` | History dengan grafik |

---

## ✏️ Add & Commit

**Menambahkan file ke staging**
```bash
git add namafile.txt        # Add 1 file
git add .                   # Add semua file
git add *.js                # Add file dengan ekstensi tertentu
```

**Commit perubahan**
```bash
git commit -m "pesan commit"           # Commit biasa
git commit -am "pesan commit"          # Add + commit sekaligus
git commit --amend -m "pesan baru"     # Edit commit terakhir
```

---

## 🌿 Bekerja dengan Branch

**Melihat branch**
```bash
git branch              # Lihat branch lokal
git branch -a           # Lihat semua branch (+ remote)
```

**Membuat & pindah branch**
```bash
git branch nama-branch              # Buat branch baru
git checkout nama-branch            # Pindah ke branch
git checkout -b nama-branch         # Buat + pindah sekaligus
```

**Mengelola branch**
```bash
git branch -m old new              # Rename branch
git branch -d nama-branch          # Hapus branch
git merge nama-branch              # Merge branch ke branch aktif
```

---

## 🌐 Remote Repository

**Setup remote**
```bash
git remote -v                                    # Lihat remote
git remote add origin <url>                      # Tambah remote
git remote set-url origin <url-baru>             # Ubah URL remote
```

**Push & Pull**
```bash
git push origin main                # Push ke remote
git push -u origin main             # Push + set upstream
git pull origin main                # Pull dari remote
git fetch origin                    # Fetch tanpa merge
```

---

## ↩️ Undo Changes

**Batalkan perubahan**
```bash
git checkout -- namafile.txt        # Buang perubahan file
git reset HEAD namafile.txt         # Unstage file
```

**Reset commit**
```bash
git reset --soft <commit>           # Reset, simpan changes
git reset <commit>                  # Reset, unstage changes
git reset --hard <commit>           # Reset, buang semua changes
```

**Revert & Clean**
```bash
git revert <commit>                 # Buat commit baru yang undo
git clean -fd                       # Hapus untracked files/folder
```

---

## 💾 Stash (Simpan Sementara)

| Command | Fungsi |
|---------|--------|
| `git stash` | Simpan perubahan sementara |
| `git stash save "pesan"` | Stash dengan pesan |
| `git stash list` | Lihat daftar stash |
| `git stash apply` | Apply stash terakhir |
| `git stash pop` | Apply + hapus stash |
| `git stash clear` | Hapus semua stash |

---

## 🔍 Diff (Lihat Perbedaan)

```bash
git diff                           # Lihat perubahan belum di-stage
git diff --staged                  # Lihat perubahan sudah di-stage
git diff namafile.txt              # Diff file tertentu
git diff branch1 branch2           # Diff antar branch
```

---

## 🏷️ Tags

```bash
git tag                            # Lihat semua tag
git tag v1.0.0                     # Buat tag
git tag -a v1.0.0 -m "pesan"       # Tag dengan pesan
git push origin v1.0.0             # Push tag ke remote
git push --tags                    # Push semua tag
```

---

## 📝 .gitignore

Buat file `.gitignore` di root project:

```
# File spesifik
secret.txt

# Ekstensi tertentu
*.log
*.tmp

# Folder
node_modules/
dist/
.env

# Kecuali file ini
!important.log
```

---

## 🔄 Workflow Standar

```bash
# 1️⃣ Clone repo
git clone https://github.com/username/repo.git

# 2️⃣ Buat branch fitur baru
git checkout -b fitur-login

# 3️⃣ Kerja & commit
git add .
git commit -m "tambah fitur login"

# 4️⃣ Push ke remote
git push -u origin fitur-login

# 5️⃣ Merge ke main (setelah review)
git checkout main
git merge fitur-login

# 6️⃣ Push main
git push origin main

# 7️⃣ Hapus branch
git branch -d fitur-login
git push origin --delete fitur-login
```

---

## 🆘 Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Conflict saat merge | `git merge --abort` |
| Rebase bermasalah | `git rebase --abort` |
| Commit terhapus | `git reflog` lalu `git checkout <commit>` |
| Undo force push | `git reflog` + `git reset --hard <commit>` |

---

## ⚡ Tips & Tricks

```bash
# Lihat siapa yang edit baris tertentu
git blame namafile.txt

# Cari commit berdasarkan keyword
git log --grep="keyword"

# Restore file dari commit lama
git checkout <commit> -- namafile.txt

# Lihat branch yang sudah di-merge
git branch --merged
```

---

## ⚠️ Peringatan

**Hati-hati dengan command ini:**
- `git reset --hard` → Akan menghapus semua perubahan
- `git push -f` → Akan overwrite history di remote
- `git clean -fd` → Akan menghapus file untracked

**Selalu backup penting sebelum menjalankan command destructive!**

---

## 📌 Quick Reference

```bash
# Cek status
git status

# Add semua
git add .

# Commit
git commit -m "pesan"

# Push
git push

# Pull
git pull

# Buat branch baru
git checkout -b nama-branch

# Merge
git merge nama-branch
```

---

**💡Tips:**
- Commit sering dengan pesan yang jelas
- Selalu pull sebelum push
- Gunakan branch untuk setiap fitur baru
- Review changes sebelum commit

---
