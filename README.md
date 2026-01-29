# 🐧 Linux Files & Directory Operations Lab 2 (User Switching + Real CLI Work)

In this lab, I practiced **moving, renaming, and deleting files/directories like an on-call engineer**, while **switching users** and **proving permissions and sudo rules actually work in real life**.

---

## 📋 Lab Overview

**Goal:**

* Switch users correctly and validate identity
* Grant controlled sudo access using **production-style sudoers.d**
* Create users/groups with proper privilege escalation
* Perform real file/directory operations: **mkdir, touch, mv, rm**
* Use **relative paths**, `~`, and wildcards safely

**Learning Outcomes:**

* Use `su -` to switch users with a full login environment
* Grant sudo safely via `/etc/sudoers.d/` instead of editing `/etc/sudoers`
* Validate sudo configuration using `visudo -c`
* Understand why sudo permission ≠ root identity (must explicitly run `sudo`)
* Use `mv` for both **move** and **rename**
* Safely remove directories with `rm -rf` and clear directory contents with `*`
* Write to protected files using `echo | sudo tee ... >/dev/null`

---

## 🛠 Step-by-Step Journey

### Step 0: Bootstrap (from Lab 1 prerequisites)

**Task:** Recreate users/groups/dirs from the previous lab setup (starting from scratch).

* Created groups: `devops`, `aws`
* Created users: `user1`, `user2`, `user3` (with home dirs + passwords)
* Set primary group for `user2` and `user3` → `devops`
* Added `aws` as a supplementary group for `user1`
* Created various directories/files + adjusted ownership/group ownership as required

> ✅ This was “setup scaffolding” so Lab 2 could focus on permissions + real CLI operations.

---

### Step 1: Switch to `user1` properly (full login shell)

**Command:**

```bash
su - user1
```

* `su` = switch user
* `-` = **full login shell** (loads user1’s environment like a fresh login)

**Verify identity:**

```bash
whoami
```

* Confirms the current session user (expected: `user1`)

---

### Step 2: Give `user1` controlled sudo access (production safe way)

#### ✅ Why `/etc/sudoers.d/` instead of editing `/etc/sudoers`?

* **One typo in `/etc/sudoers` can break sudo completely** (risk of lockout)
* Drop-in rules are:

  * isolated
  * reversible
  * auditable
  * automation-friendly (Cloud-Init / Ansible style)

#### 2.1 Add `user1` to the admin group (wheel)

Back to root:

```bash
exit
```

Then:

```bash
usermod -aG wheel user1
```

* `-a` = append (don’t overwrite groups)
* `-G` = supplementary groups
* `wheel` = traditional admin group on RHEL/Amazon Linux families

#### 2.2 Create a sudoers drop-in rule for user1

```bash
echo "user1 ALL=(ALL) NOPASSWD:ALL" | tee /etc/sudoers.d/010-user1 >/dev/null
```

* `echo` outputs a **sudo policy rule**
* `tee` writes it to a root-owned file
* `>/dev/null` hides tee’s standard output (clean automation output)

#### 2.3 Lock down permissions (sudo is strict)

```bash
chmod 440 /etc/sudoers.d/010-user1
```

* `440` = read for owner + group, no write for anyone
* Sudo **ignores unsafe permissions** by design

#### 2.4 Validate sudo config safely

```bash
visudo -c
```

* “Compiler check” for sudo rules
* Output showed:

  * `/etc/sudoers: parsed OK`
  * `/etc/sudoers.d/010-user1: parsed OK`
 
<img width="335" height="63" alt="Screenshot 2026-01-29 at 09 54 02" src="https://github.com/user-attachments/assets/1a5e5bf5-1b1e-4db0-8b60-29efcc847b85" />

---

### Step 3: Log back into `user1` and create groups + users (with sudo)

```bash
su - user1
```

Create groups:

```bash
sudo groupadd app
sudo groupadd database
```

Create users with home directories:

```bash
sudo useradd -m user4
sudo useradd -m user5
```

Set passwords:

```bash
sudo passwd user4
sudo passwd user5
```

✅ Key insight learned here:

> Being allowed to use sudo ≠ being root.
> You must still explicitly run privileged commands **with `sudo`**.

---

### Step 4: Log in as `user4` and hit real permission boundaries

```bash
su - user4
```

Tried creating a directory under `/`:

```bash
mkdir -p /dir6/dir4
```

❌ Permission denied (expected — normal users can’t write to `/`)

Tried again with sudo:

```bash
sudo mkdir -p /dir6/dir4
```

❌ `user4 is not in the sudoers file`

✅ Lesson:

* Only users/groups explicitly allowed in sudo rules can run sudo.
* Not every user should be sudo-enabled.

---

### Step 5: Fix sudo for user4 by adding to wheel (group-based access)

Exit back to root:

```bash
exit
exit
```

Add user4 to wheel:

```bash
usermod -aG wheel user4
```

Log back in:

```bash
su - user4
```

Test:

```bash
sudo mkdir -p /dir6/dir4
```

Verify:

```bash
ls -ld /dir6/dir4
```

Create a protected file:

```bash
sudo touch /f3
ls -ld /f3
```

✅ Worked — wheel group sudo policy was active.

---

### Step 6: Move and rename files (on-call style)

Move a file:

```bash
sudo mv /dir1/f1 /dir2/dir1/dir2/
```

Verify:

```bash
ls -l /dir2/dir1/dir2/f1
```

Rename a file:

```bash
sudo mv /f2 /f4
```

Verify:

```bash
ls -l /f4
ls -l /f2
```

✅ `mv` is both:

* **move** (when destination is a directory)
* **rename** (when destination is a new filename)

---

### Step 7: Create dirs in another user’s home (as user1)

Back to root then into user1:

```bash
exit
su - user1
```

Create directory inside user2’s home:

```bash
sudo mkdir -p /home/user2/dir1
sudo ls -ld /home/user2/dir1
```

---

### Step 8: Use relative paths + create a file under `/opt`

Navigate:

```bash
cd /dir2/dir1/dir2/dir10
pwd
```

Create file using relative path traversal (../):

```bash
sudo touch ../../../../opt/dir14/dir10/f1
```

Verify:

```bash
ls -ld /opt/dir14/dir10/f1
```

✅ Insight:

* Extra `../` beyond the root just becomes redundant — you don’t “go above /”.

---

### Step 9: Move file to home using `~`

```bash
sudo mv /opt/dir14/dir10/f1 ~/
```

Verify:

```bash
ls -l ~/f1
```

* `~` expands to the current user’s home directory

---

### Step 10: Dangerous deletes (and how to think about them)

#### 10.1 Delete a directory recursively (gone forever)

```bash
sudo rm -rf /dir4
```

* `rm` = remove
* `-r` = recursive
* `-f` = force (no prompts, ignore missing files)

#### 10.2 Delete all children inside a directory but keep the directory

```bash
sudo rm -rf /opt/dir14/*
```

* `*` expands to everything inside `/opt/dir14/`
* `/opt/dir14` remains, contents deleted

**Safety preview tip:**

```bash
ls /opt/dir14/*
```

Verify empty:

```bash
ls -la /opt/dir14
```

---

### Step 11: Write text into a protected file (clean output)

```bash
echo "Linux assessment for a DevOps Engineer!! Learn with Fun!!" | sudo tee /f3 >/dev/null
```

* Writes to `/f3` (root-protected)
* Redirects tee output to `/dev/null` (clean screen)

Verify:

```bash
cat /f3
```

---

## ✅ Key Commands Summary

| Task                     | Command / Notes                                                                  |
| ------------------------ | -------------------------------------------------------------------------------- |
| Switch user (full login) | `su - user1`                                                                     |
| Confirm identity         | `whoami`                                                                         |
| Add user to wheel        | `usermod -aG wheel user1`                                                        |
| Create sudoers drop-in   | `echo "user1 ALL=(ALL) NOPASSWD:ALL" \| tee /etc/sudoers.d/010-user1 >/dev/null` |
| Lock sudoers file perms  | `chmod 440 /etc/sudoers.d/010-user1`                                             |
| Validate sudo rules      | `visudo -c`                                                                      |
| Create group             | `sudo groupadd app`                                                              |
| Create user w/ home      | `sudo useradd -m user4`                                                          |
| Create dirs              | `sudo mkdir -p /dir6/dir4`                                                       |
| Create file              | `sudo touch /f3`                                                                 |
| Move file                | `sudo mv /dir1/f1 /dir2/dir1/dir2/`                                              |
| Rename file              | `sudo mv /f2 /f4`                                                                |
| Move to home             | `sudo mv /opt/dir14/dir10/f1 ~/`                                                 |
| Delete directory         | `sudo rm -rf /dir4`                                                              |
| Clear directory contents | `sudo rm -rf /opt/dir14/*`                                                       |
| Write to protected file  | `echo "..." \| sudo tee /f3 >/dev/null`                                          |

---

## 💡 Notes / Tips

* `su - user` is the **correct** way to switch users for real troubleshooting because it loads the target user’s full environment.
* `/etc/sudoers.d/` is the **professional** way to grant sudo rules:

  * isolated changes
  * easy rollback
  * automation-friendly
* Being in an admin group (like `wheel`) only matters **if sudoers has a rule that honors that group**.
* Always run `visudo -c` after sudoers changes.
* `rm -rf` is an “incident-level” command — always pause and sanity-check paths.
* Use `ls /path/*` as a safe preview before wildcard deletes.

---

## 📌 Lab Summary

| Step                          | Status | Key Takeaways                                                      |      
| ----------------------------- | ------ | ------------------------------------------------------------------ | 
| User switching w/ environment | ✅      | `su -` loads a full login shell                                    |       
| Safe sudo config for user1    | ✅      | Use `/etc/sudoers.d/` + `chmod 440` + `visudo -c`                  |    
| Groups/users creation w/ sudo | ✅      | sudo permissions ≠ root identity                                   |      
| User4 sudo failure & fix      | ✅      | Not every user is sudo-enabled; wheel works if sudoers supports it |   
| Move + rename operations      | ✅      | `mv` handles both move + rename                                    |   
| Relative paths + `~`          | ✅      | `../../..` works; `~` expands to home                              |    
| Deletions + wildcard deletes  | ✅      | `rm -rf` is powerful; `*` deletes contents not the dir             |  
| Write to root file cleanly    | ✅      | `echo sudo tee ... >/dev/null`                                     | 
