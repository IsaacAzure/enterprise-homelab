# SSH Hardening

## Stage 1 – Create a dedicated SSH administration account

**Goal:** Avoid using root for remote administration.

I created a dedicated administrative account on the Ubuntu server:

```bash
sudo adduser sysadmin
```

I then gave the account sudo privileges by adding it to the `sudo` group:

```bash
sudo usermod -aG sudo sysadmin
```

I verified the account and its group membership. The output showed `sudo` in its groups:

```bash
id sysadmin
```

Finally, I checked its sudo access, which showed `(ALL : ALL) ALL`:

```bash
sudo -l -U sysadmin
```

![ssh admin account](../assets/images/ssh_administration_account.png)

!!! note
    A non-standard username is not a meaningful security control by itself. The benefit is using a dedicated, identifiable account rather than permitting direct root login.

---

## Stage 2 – Configure SSH key-based authentication

**Goal:** Replace password logins with an Ed25519 key pair, so only a machine holding the private key can log in as `sysadmin`.

### How the key pair works

| Key | Lives on | Purpose |
| --- | --- | --- |
| Private key (`id_ed25519`) | The client (Windows admin workstation). It never leaves this machine. | Proves the client's identity |
| Public key (`id_ed25519.pub`) | The server, in `/home/sysadmin/.ssh/authorized_keys` | Lets the server check the private key |

I generated the key pair on the **client**, the machine I connect *from*, not on the Ubuntu server, and then copied the public key to the server.

!!! tip "Lesson learned"
    I first generated the key pair on the Ubuntu server under my main account. That put the private key on the wrong machine, and it wasn't linked to the `sysadmin` account at all. I deleted it and generated a new pair on the Windows client.

### Step 1 – Check the OpenSSH client

I confirmed the OpenSSH client was installed by running this in PowerShell on the Windows admin workstation:

```powershell
ssh -V
```

The OpenSSH client is built into Windows 10/11 and Windows Server 2019+.

### Step 2 – Generate the key pair on the client

I generated an Ed25519 key pair:

```powershell
ssh-keygen -t ed25519 -C "sysadmin-access"
```

- `-t ed25519` uses the Ed25519 algorithm (modern, fast and secure).
- `-C "sysadmin-access"` adds a comment to label the key.
- I set a passphrase to protect the private key if the file is ever copied.

The keys were saved in the Windows user's profile: `C:\Users\<user>\.ssh\`.

### Step 3 – Copy the public key to the server

Most guides use `ssh-copy-id sysadmin@SERVER_IP`, but `ssh-copy-id` is a Linux/macOS script and is **not available on Windows**. I used this PowerShell equivalent:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh sysadmin@192.168.150.100 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

This asked for the `sysadmin` **account password** one last time.

#### Command breakdown

**Windows side (before the pipe)**

| Piece | What it does |
| --- | --- |
| `type` | PowerShell alias for `Get-Content`. Prints the file's contents (the Windows equivalent of `cat`) |
| `$env:USERPROFILE` | Environment variable holding the logged-in user's folder, e.g. `C:\Users\klib`. This is a real variable, not a placeholder to replace with a username |
| `\.ssh\id_ed25519.pub` | The **public** key. The private key never leaves Windows |
| `\|` | Pipe: sends the output of the left command as input to the right command |

**The connection**

| Piece | What it does |
| --- | --- |
| `ssh sysadmin@192.168.150.100` | Connects to the Ubuntu server as `sysadmin` |
| `"..."` | Runs the quoted command on the server instead of opening an interactive shell. The piped key arrives as that command's input |

**Linux side (inside the quotes, runs on Ubuntu)**

| Piece | What it does |
| --- | --- |
| `~` | The logged-in user's home directory: `/home/sysadmin` |
| `mkdir -p ~/.ssh` | Creates `.ssh`. `-p` means no error if it already exists, so the command is safe to re-run |
| `&&` | Runs the next command only if the previous one succeeded |
| `cat >> ~/.ssh/authorized_keys` | `cat` reads the piped key; `>>` **appends** it to `authorized_keys`, creating the file if needed |
| `chmod 700 ~/.ssh` | Owner gets rwx; group and others get nothing |
| `chmod 600 ~/.ssh/authorized_keys` | Owner gets rw; group and others get nothing |

!!! warning "`>>` vs `>`"
    `>>` appends to the file. `>` would overwrite it and remove any keys already authorised. Always append to `authorized_keys`.

!!! info "Why the permissions matter"
    SSH checks the permissions on `.ssh` and `authorized_keys`. If other users could write to them, someone could add their own key, so SSH ignores the key and falls back to password login. Wrong permissions are one of the most common reasons key-based login fails.

### Step 4 – Test key-based login

I tested the login from the Windows client. It asked for the key passphrase rather than the account password, confirming key-based authentication was working:

```powershell
ssh sysadmin@192.168.150.100
```

| Prompt | Meaning |
| --- | --- |
| Asks for the **key passphrase** | Key-based authentication is working ✓ |
| Asks for the **account password** | The key was not accepted. Check `authorized_keys` and its permissions |

On the server, I confirmed the key and permissions were in place:

```bash
cat ~/.ssh/authorized_keys      # should contain a line starting with ssh-ed25519
ls -ld ~/.ssh                   # drwx------
ls -l ~/.ssh/authorized_keys    # -rw-------
```

!!! danger "Before disabling password login"
    Keep an existing SSH session open and confirm key-based login works **before** setting `PasswordAuthentication no` in the next stage. The virt-manager console is a fallback if access is lost.
