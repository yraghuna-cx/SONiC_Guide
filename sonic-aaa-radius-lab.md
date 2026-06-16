# SONiC AAA with FreeRADIUS — Lab Guide for User Account Validation

This is a structured, hands-on lab to understand exactly *where* user accounts live (Debian local files vs. RADIUS vs. NSS-mapped) under three scenarios.

---

## Table of Contents

- [Lab Topology & Prerequisites](#lab-topology--prerequisites)
- [Step 1 — Setup](#step-1--setup)
  - [Step 1.1 — Install and Configure FreeRADIUS (on the RADIUS VM)](#step-11--install-and-configure-freeradius-on-the-radius-vm)
  - [Step 1.2 — Configure SONiC AAA (on the switch)](#step-12--configure-sonic-aaa-on-the-switch)
  - [Step 1.3 — Create the Local-Only Test Users on SONiC](#step-13--create-the-local-only-test-users-on-sonic)
- [Step 2 — Scenario 1: User Exists ONLY Locally](#step-2--scenario-1-user-exists-only-locally)
- [Step 3 — Scenario 2: User Exists BOTH Locally AND on RADIUS](#step-3--scenario-2-user-exists-both-locally-and-on-radius)
- [Step 4 — Scenario 3: User Exists ONLY on RADIUS](#step-4--scenario-3-user-exists-only-on-radius)
- [Step 5 — Side-by-Side Summary Table](#step-5--side-by-side-summary-table)
- [Key Takeaways](#key-takeaways)
- [Appendix — Community SONiC Bug for RADIUS-Only Users](#appendix--community-sonic-bug-for-radius-only-users)

---

## Lab Topology & Prerequisites

```
┌──────────────────┐         RADIUS           ┌──────────────────┐
│  FreeRADIUS VM   │◄────── UDP/1812 ───────► │   SONiC Switch   │
│  172.20.3.104    │                          │  172.20.3.100    │
│  Debian/Ubuntu   │                          │  (admin/YourPwd) │
└──────────────────┘                          └──────────────────┘
                                                       ▲
                                                       │ SSH
                                                  ┌────┴────┐
                                                  │ Test PC │
                                                  └─────────┘
```

**You'll need 3 test usernames:**

| Username    | Local? | RADIUS? | Scenario |
|-------------|--------|---------|----------|
| `localonly` | ✅     | ❌      | 1        |
| `admin`     | ✅     | ✅      | 2        |
| `radonly`   | ❌     | ✅      | 3        |

---

## Step 1 — Setup

### Step 1.1 — Install and Configure FreeRADIUS (on the RADIUS VM)

```bash
sudo apt update
sudo apt install -y freeradius freeradius-utils
sudo systemctl stop freeradius
```

**Add a shared secret and client (the SONiC switch):**

Edit `/etc/freeradius/3.0/clients.conf`:

```conf
client sonic-switch {
    ipaddr   = 172.20.3.100
    secret   = testing123
    nastype  = other
}
```

**Add test users with priv-lvl AV-pairs:**

Edit `/etc/freeradius/3.0/users` (or `/etc/freeradius/3.0/mods-config/files/authorize`):

```conf
admin  Cleartext-Password := "admin"
    Service-Type = NAS-Prompt-User,
    Cisco-AVPair = "shell:priv-lvl=15"

radonly   Cleartext-Password := "radonly"
    Service-Type = NAS-Prompt-User,
    Cisco-AVPair = "shell:priv-lvl=15"
```

> **Note:** `localonly` is intentionally **NOT** added to RADIUS.

**Start FreeRADIUS in debug mode (foreground) for the lab:**

```bash
sudo freeradius -X
```

### Step 1.2 — Configure SONiC AAA (on the switch)

```bash
# Add the RADIUS server
sudo config radius add 172.20.3.104 -k testing123

# Set authentication order: RADIUS first, fallback to local
sudo config aaa authentication login radius local

# Verify
show aaa
show radius
```

Expected `show aaa`:

```
AAA authentication login        radius,local
AAA authentication failthrough  False
```

### Step 1.3 — Create the Local-Only Test Users on SONiC

```bash
# Scenario 1 user — local only
sudo useradd -m -s /bin/bash -G sudo,docker localonly
sudo passwd localonly

# Scenario 2 user — local copy (will also exist on RADIUS)
sudo useradd -m -s /bin/bash -G sudo,docker admin
sudo passwd admin
# NOTE: deliberately use a DIFFERENT password from RADIUS so we can prove
# which backend authenticated.
```

---

## Step 2 — Scenario 1: User Exists ONLY Locally

### Step 2.1 — Pre-test baseline (run on SONiC)

```bash
grep localonly /etc/passwd
# Expected: localonly:x:1002:1002::/home/localonly:/bin/bash

getent passwd localonly
# Expected: same as above (came from `files` source)

id localonly
# Expected: uid=1002(localonly) gid=1002(localonly) groups=1002(localonly),27(sudo),...
```

### Step 2.2 — Test login

From the test PC:

```bash
ssh localonly@172.20.3.100
# Password: LocalPass1
```

### Step 2.3 — Watch the FreeRADIUS console

You **WILL** see an Access-Request arrive (because `radius` is first in the auth order):

```
(0) Received Access-Request Id 1 from 172.20.3.100:...
(0)   User-Name = "localonly"
(0) Sending Access-Reject Id 1   ← user not in RADIUS users file
```

### Step 2.4 — Watch SONiC `auth.log`

```bash
sudo tail -30 /var/log/auth.log
```

Expected sequence:

```
sshd: pam_radius_auth: ... Access-Reject for localonly
```

> **Note:** The local backend only kicks in when the primary server is **unreachable**, not when it returns an Access-Reject (e.g., wrong password). To make local also kick in on a reject, you must explicitly enable failthrough:
>
> ```bash
> sudo config aaa authentication failthrough enable
> ```

### Scenario 1 Conclusion

| Question                                | Answer                                                                |
|-----------------------------------------|-----------------------------------------------------------------------|
| Is the user in `/etc/passwd`?           | **YES** (you created it with `useradd`)                               |
| Did NSS use `files` or `radius`?        | **files**                                                             |
| Did PAM use `pam_unix` or `pam_radius`? | **pam_unix**, but only after RADIUS rejects **and** failthrough is on (or RADIUS is unreachable) |
| New account created during login?       | **NO**                                                                |

---

## Step 3 — Scenario 2: User Exists BOTH Locally AND on RADIUS

### Step 3.1 — Pre-test baseline

```bash
grep admin /etc/passwd
# Expected: admin:x:1003:1003::/home/admin:/bin/bash
```

### Step 3.2 — Test #1: Login with the **RADIUS** password

```bash
ssh admin@172.20.3.100
# Password: RadPass1   ← the RADIUS one
```

**FreeRADIUS console:**

```
(0) Received Access-Request for admin
(0) Sending Access-Accept            ← RADIUS authenticated
(0)   Cisco-AVPair = "shell:priv-lvl=15"
```

**SONiC `/var/log/auth.log`:**

```
pam_radius_auth: authentication succeeded for admin
```

### Step 3.3 — Test #2: Logout, then login with the **LOCAL** password

```bash
ssh admin@172.20.3.100
# Password: LocalPassDifferent
```

This **should FAIL** (since `radius local` does NOT failthrough by default — it only falls back if RADIUS is *unreachable*, not if it *rejects*):

```
Permission denied
```

To prove failthrough behavior, enable it:

```bash
sudo config aaa authentication failthrough enable
```

Now retry — the local password works because `failthrough` lets PAM continue past a RADIUS reject.

### Step 3.4 — Test #3: Stop FreeRADIUS, login with the local password

```bash
# On RADIUS VM:
# Press Ctrl-C to stop `freeradius -X`

# On test PC:
ssh admin@172.20.3.100
# Password: LocalPassDifferent  → SUCCESS (RADIUS unreachable → local fallback)
```

### Step 3.5 — Post-login validation (after a RADIUS-authenticated login)

```bash
whoami                    # → admin
id                        # → uid=1003(admin) — the LOCAL UID
grep admin /etc/passwd    # → still the same single entry
ls -ld /home/admin        # → unchanged
```

### Scenario 2 Conclusion

| Question                                       | Answer                                            |
|------------------------------------------------|---------------------------------------------------|
| Is the user in `/etc/passwd`?                  | **YES** (already existed)                         |
| Did NSS resolve via `files` or RADIUS mapper?  | **files** — local entry takes priority            |
| Which password worked?                         | **RADIUS** when reachable, **local** as fallback  |
| Does RADIUS auth create a duplicate Linux user?| **NO**                                            |
| Where do group/sudo rights come from?          | **Local `/etc/group`**, NOT from RADIUS priv-lvl  |

> **Note:** When the user exists locally, the RADIUS `priv-lvl=15` AV-pair is essentially **ignored** for authorization — local groups win. This is why mixing local and RADIUS for the same name is discouraged.

---

## Step 4 — Scenario 3: User Exists ONLY on RADIUS

### Step 4.1 — Pre-test baseline

```bash
grep radonly /etc/passwd
# Expected: (no output) — user does NOT exist locally

getent passwd radonly
# Expected: depends on NSS config (see below)
```

### Step 4.2 — Inspect SONiC's NSS configuration

```bash
cat /etc/nsswitch.conf | grep -E '^(passwd|group|shadow):'
```

**Expected output:**

```
# /etc/nsswitch.conf
#
# Example configuration of GNU Name Service Switch functionality.
# If you have the `glibc-doc-reference' and `info' packages installed, try:
# `info libc "Name Service Switch"' for information about this file.

passwd:         files radius
group:          files
shadow:         files
gshadow:        files

hosts:          files dns
networks:       files

protocols:      db files
services:       db files
ethers:         db files
rpc:            db files

netgroup:       nis
```

Inspect the RADIUS-NSS mapper configuration:

```bash
cat /etc/radius_nss.conf 2>/dev/null || cat /etc/nss_mapuser.conf
```

You'll see something like:

```
default_user=remote_user
default_user_group=remote_user
```

### Step 4.3 — Confirm the **template** accounts exist locally

SONiC pre-creates these — they are the "shells" RADIUS users get mapped into:

```bash
grep -E 'remote_user' /etc/passwd
```

**Expected output:**

```
remote_user:x:998:998::/home/remote_user:/bin/bash
remote_user_su:x:997:997::/home/remote_user_su:/bin/bash
```

### Step 4.4 — Test login as `radonly`

```bash
# Make sure freeradius -X is running again on the RADIUS VM
ssh radonly@172.20.3.100
# Password: RadPass2
```

**Expected FreeRADIUS console output:**

```
(0) Received Access-Request for radonly
(0) Sending Access-Accept
(0)   Cisco-AVPair = "shell:priv-lvl=15"
```

### Step 4.5 — Post-login validation

```bash
# Inside the SSH session as radonly:
whoami
# → radonly        (NSS reports the RADIUS name)

id
# → uid=998(radonly) gid=997(remote_user_su) groups=997(remote_user_su),27(sudo),...
#   ▲ name is "radonly" but UID belongs to the template account!

# Now exit and check from another admin session:
exit
ssh admin@172.20.3.100

grep radonly /etc/passwd
# → (no output)   ← NO Linux account was created!

getent passwd radonly
# → radonly:x:998:998:remote user:/home/radonly:/bin/bash
#   ▲ This came from libnss_mapuser, NOT from /etc/passwd

ls /home/
# → admin  localonly  remote_user  remote_user_su
#   ▲ Note: NO /home/radonly directory

ls -ld /home/radonly 2>/dev/null
# → No such file or directory (unless pam_mkhomedir created one)
```

### Step 4.6 — Verify the auth chain

```bash
sudo tail -40 /var/log/auth.log | grep radonly
```

Expected:

```
sshd: pam_radius_auth: authentication succeeded for radonly
sshd: pam_mapuser: mapped radonly to remote_user_su (priv-lvl=15)
sshd: session opened for user radonly by (uid=0)
```

### Scenario 3 Conclusion

| Question                                   | Answer                                                            |
|--------------------------------------------|-------------------------------------------------------------------|
| Is the user in `/etc/passwd`?              | **NO** — never created                                            |
| Where does the user "appear"?              | Only via the **NSS `mapuid`/`mapname` module**, dynamically       |
| What UID does the user actually run as?    | The **template's** UID (e.g., `remote_user_su` = 997)             |
| Does `useradd` get called automatically?   | **NO**                                                            |
| Where do sudo/docker rights come from?     | The **template account's** group memberships                      |
| Does the home directory exist?             | **No** (unless `pam_mkhomedir` is enabled in PAM)                 |

---

## Step 5 — Side-by-Side Summary Table

| Aspect                          | Scenario 1: Local only       | Scenario 2: Both                              | Scenario 3: RADIUS only                       |
|---------------------------------|------------------------------|-----------------------------------------------|-----------------------------------------------|
| Entry in `/etc/passwd`?         | ✅ Yes                       | ✅ Yes                                        | ❌ No                                         |
| Visible in `getent passwd`?     | ✅ Yes (from `files`)        | ✅ Yes (from `files`)                         | ✅ Yes (from `mapuid`)                        |
| Authenticated by                | `pam_unix`                   | `pam_radius` (then `pam_unix` fallback)       | `pam_radius`                                  |
| Real Linux UID?                 | ✅ Own UID                   | ✅ Own UID                                    | ⚠️ Borrowed from template                     |
| Home dir auto-created?          | ✅ By `useradd`              | ✅ By `useradd`                               | ❌ Unless `pam_mkhomedir`                     |
| `priv-lvl` from RADIUS used?    | n/a                          | ❌ Ignored                                    | ✅ Determines template (`remote_user` vs `_su`) |
| Sudo rights source              | Local `/etc/group`           | Local `/etc/group`                            | Template's `/etc/group`                       |
| Account persists after logout?  | ✅ Yes                       | ✅ Yes                                        | ❌ No (NSS resolves on demand)                |

---

## Key Takeaways

1. **`useradd` is the ONLY thing that puts a user in `/etc/passwd`** *on stock SONiC*. RADIUS authentication never does this. ⚠️ **Exception:** customized builds with `libnss-radius` **do** call `useradd` from inside the NSS lookup path — see the Appendix for details before assuming your switch is stock.
2. **NSS makes RADIUS users *appear* to exist** — but they're synthetic mappings to pre-existing template accounts (`remote_user`, `remote_user_su`).
3. **The `priv-lvl` AV-pair only matters in Scenario 3** (RADIUS-only users). For locally-defined users, local groups always win.
4. **`getent` vs `grep /etc/passwd`** is your single best diagnostic — if they disagree, the user is coming from a non-`files` NSS backend (i.e., RADIUS).
5. **Failthrough behavior** (`config aaa authentication failthrough enable`) determines whether a *RADIUS reject* lets PAM try local — different from RADIUS being *unreachable*.

---

## Appendix — Community SONiC Bug for RADIUS-Only Users

> **Note:** There is a known bug in **community SONiC** where Scenario 3 (RADIUS-only users) does not work — the automatic local-account creation step fails. Scenario 3 works correctly on **Cisco Enterprise SONiC**.

### Failed Scenario — Virtual SONiC (community build)

Local user creation fails due to the bug.

`/var/log/auth.log` excerpt:

```log
admin@sonic:~$ sudo tail -f /var/log/auth.log
2026 Jun 15 19:25:13.753580 sonic INFO sshd-session[2040521]: Connection from 172.20.3.1 port 60074 on 10.0.0.15 port 22 rdomain ""
2026 Jun 15 19:25:13.829025 sonic INFO sshd-session[2040521]: nss: "/var/cache/radius/user/cisco123/Management-Privilege-Level": Absent.
2026 Jun 15 19:25:13.829468 sonic INFO sshd-session[2040521]: nss: sshd-session: [accepted]: Lookup cisco123
2026 Jun 15 19:25:13.829659 sonic INFO sshd-session[2040521]: nss: Creating user "cisco123"
2026 Jun 15 19:25:13.835512 sonic ERR  sshd-session[2040521]: nss: /usr/sbin/useradd cisco123 failed   ← Failed due to bug
2026 Jun 15 19:25:13.835796 sonic INFO sshd-session[2040521]: nss: User cisco123 not found in local db: 2
2026 Jun 15 19:25:13.836026 sonic INFO sshd-session[2040521]: Invalid user cisco123 from 172.20.3.1 port 60074
2026 Jun 15 19:25:16.782262 sonic INFO sshd-session[2040521]: pam_succeed_if(sshd:auth): requirement "user = root" not met by user "cisco123"
2026 Jun 15 19:25:17.785613 sonic INFO sshd-session[2040521]: Failed password for invalid user cisco123 from 172.20.3.1 port 60074 ssh2
2026 Jun 15 19:25:17.803727 sonic ERR  sshd-session[2040521]: error: maximum authentication attempts exceeded for invalid user cisco123 from 172.20.3.1 port 60074 ssh2 [preauth]
2026 Jun 15 19:25:17.803885 sonic INFO sshd-session[2040521]: Disconnecting invalid user cisco123 172.20.3.1 port 60074: Too many authentication failures [preauth]
2026 Jun 15 19:25:17.808168 sonic INFO sshd[880]: srclimit_penalise: ipv4: new 172.20.3.1/32 deferred penalty of 5 seconds for penalty: failed authentication
```

### Root Cause

When the username already exists in `/etc/passwd`, RADIUS authentication works. When it does **not** exist, the password OpenSSH hands to PAM is a "garbled" sentinel string instead of what the user typed.

The **garbled password** is an intentional OpenSSH sentinel string used whenever the user does not exist locally. If the user is unknown, `sshd` still runs the full PAM authentication chain, but substitutes this fixed fake password so the request takes the same time and looks identical on the wire as a wrong password for a real user (a timing-attack mitigation).

Authentication flow when the local account does not exist:

```text
ssh cisco123@172.20.3.100
   │
   ▼
sshd: getpwnam("cisco123")  →  not in /etc/passwd
   │
   ▼
nss-radius tries to create user via /usr/sbin/useradd  →  FAILS
   │
   ▼
sshd flags "Invalid user cisco123"  →  enters FAKE-USER mode
   │
   ▼
sshd hands PAM the fake password "\b\n\r\177INCORRECT"
   │
   ▼
pam_radius_auth encrypts that and sends it to FreeRADIUS
   │
   ▼
FreeRADIUS compares it to the real password  →  Access-Reject
```

### Working Scenario — Cisco Enterprise SONiC on Hardware

The NSS module successfully invokes `useradd`, creating the local account on the fly. RADIUS authentication then proceeds against the newly created user.

`/var/log/auth.log` excerpt:

```log
2026 Jun 15 19:18:56.992724 t0-r1-Leaf1 INFO sshd[3997682]: Connection from 10.26.167.95 port 60969 on 10.29.157.41 port 22 rdomain "mgmt"
2026 Jun 15 19:18:58.845472 t0-r1-Leaf1 INFO sshd[3997682]: nss: "/var/cache/radius/user/cisco123/Management-Privilege-Level": Absent.
2026 Jun 15 19:18:58.845654 t0-r1-Leaf1 INFO sshd[3997682]: nss: sshd: [accepted]: Lookup cisco123
2026 Jun 15 19:18:58.845755 t0-r1-Leaf1 INFO sshd[3997682]: nss: Creating user "cisco123"
2026 Jun 15 19:18:58.849754 t0-r1-Leaf1 INFO useradd[3997709]: nss: "/var/cache/radius/user/cisco123/Management-Privilege-Level": Absent.
2026 Jun 15 19:18:58.853734 t0-r1-Leaf1 INFO useradd[3997709]: new group: name=cisco123, GID=1058
2026 Jun 15 19:18:58.854187 t0-r1-Leaf1 INFO useradd[3997709]: new user: name=cisco123, UID=1057, GID=1058, home=/home/cisco123, shell=/bin/bash, from=none
2026 Jun 15 19:18:58.854991 t0-r1-Leaf1 INFO useradd[3997709]: nss: "/var/cache/radius/user/cisco123/Management-Privilege-Level": Absent.
2026 Jun 15 19:18:58.959649 t0-r1-Leaf1 INFO sshd[3997682]: Failed publickey for cisco123 from 10.26.167.95 port 60969 ssh2: RSA SHA256:aLwBKzEy2kZyt5267pAfDpIybvS2XZL+kDjLqHwazTw
2026 Jun 15 19:18:59.053661 t0-r1-Leaf1 INFO sshd[3997682]: Failed publickey for cisco123 from 10.26.167.95 port 60969 ssh2: RSA SHA256:G0oyDTPmVEdvfaeHQCtjC+QKp71DgF9pckul1VaPm9o
2026 Jun 15 19:18:59.148171 t0-r1-Leaf1 INFO sshd[3997682]: Failed publickey for cisco123 from 10.26.167.95 port 60969 ssh2: RSA SHA256:Rz2rTXVq853u4ZwVp3LqbBos23w37FbalpQqVNyE4RA
2026 Jun 15 19:18:59.243261 t0-r1-Leaf1 INFO sshd[3997682]: Failed publickey for cisco123 from 10.26.167.95 port 60969 ssh2: ED25519 SHA256:FmCo2xksD18uJxawx6bfpplyM8FvRQfJY4xkN+GzWYA
2026 Jun 15 19:19:01.348491 t0-r1-Leaf1 INFO sshd[3997682]: pam_succeed_if(sshd:auth): requirement "user = root" not met by user "cisco123"
2026 Jun 15 19:19:02.350562 t0-r1-Leaf1 NOTICE sshd[3997682]: pam_unix(sshd:auth): authentication failure; logname= uid=0 euid=0 tty=ssh ruser= rhost=10.26.167.95  user=cisco123
2026 Jun 15 19:19:04.984885 t0-r1-Leaf1 INFO sshd[3997682]: Failed password for cisco123 from 10.26.167.95 port 60969 ssh2
```

`/etc/passwd` after the login attempt:

```bash
admin@t0-r1-Leaf1:~$ cat /etc/passwd | grep cisco123
cisco123:x:1057:1058:Unconfirmed-1781551138:/home/cisco123:/bin/bash
```

The `Unconfirmed-...` GECOS field is set by the RADIUS-NSS plugin and is replaced once the user successfully completes authentication.