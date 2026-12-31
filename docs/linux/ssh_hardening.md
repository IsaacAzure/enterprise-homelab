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

---

## Stage 3 – Harden the SSH server configuration

**Goal:** Allow key-based logins only, block direct root login and restrict SSH access to named accounts.

### Step 1 – Edit the SSH server configuration

On the Ubuntu server, I edited the SSH daemon's configuration file:

```bash
sudo nano /etc/ssh/sshd_config
```

I made the following changes:

```text
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin no
AllowUsers sysadmin
```

| Setting | What I changed | Effect |
| --- | --- | --- |
| `PubkeyAuthentication yes` | Uncommented. `yes` is already the default, so this makes it explicit | Allows SSH key logins |
| `PasswordAuthentication no` | Uncommented and set to `no` | Blocks password logins, so a private key is required |
| `PermitRootLogin no` | Uncommented and set to `no` | Blocks logging in directly as root |
| `AllowUsers sysadmin` | Added | Only the listed accounts can log in over SSH |

### Step 2 – Apply the changes

I checked the configuration for errors and reloaded the SSH service:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

`sshd -t` tests the configuration and prints nothing if it is valid. The `&&` means the reload only runs if the test passes, so a typo cannot take SSH down.

### Step 3 – Test without closing the existing session

I kept my original SSH session as `sysadmin` open, so I still had access if the changes locked me out. From the Windows client, I opened a second session:

```powershell
ssh sysadmin@192.168.150.100
```

!!! success "sysadmin login succeeded"
    The new session connected using the SSH key, confirming the changes had not broken access for the administration account.

To confirm `AllowUsers` was enforced, I deliberately listed only `sysadmin` at first, then tried logging in with `solo`, the main account I had used for all Ubuntu Server work so far:

```powershell
ssh solo@192.168.150.100
```

!!! failure "solo login denied (expected)"
    ```text
    Permission denied, please try again.
    ```
    `AllowUsers` works as an allow list: any account not named in it is refused, even if its credentials are valid. Because I had only listed `sysadmin`, `solo` was blocked, which confirmed the setting was working.

### Step 4 – Add the main account to AllowUsers

With the restriction confirmed, I used the original `sysadmin` session that was still open to add `solo` to the /etc/ssh/sshd_config file, completing the list of accounts that need SSH access:

```text
AllowUsers sysadmin solo
```

I reloaded SSH and opened a new connection as `solo`, which succeeded.

!!! note "Why the open session mattered"
    Keeping the first session open meant I could test a restrictive setting safely. If a change had locked out every account, I could still have fixed it from that session instead of needing the virt-manager console.

### Step 5 – Fix the password authentication override

Checking the effective configuration showed password logins were still enabled:

```bash
sudo sshd -T | grep -i passwordauthentication
# passwordauthentication yes
```

```bash
sudo grep -ri passwordauthentication /etc/ssh/sshd_config.d/
# /etc/ssh/sshd_config.d/50-cloud-init.conf:PasswordAuthentication yes
```

!!! failure "Setting overridden"
    `sshd_config` loads the files in `sshd_config.d/` first, and `sshd` uses the first value it finds. The cloud-init file was overriding my `PasswordAuthentication no`.

Before disabling passwords, I copied my public key to `solo` as well, so it would not be locked out. I then set `PasswordAuthentication no` in `50-cloud-init.conf`. `KbdInteractiveAuthentication no` was already set by default.

```bash
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh solo@192.168.150.100 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

### Step 6 – Replace AllowUsers with AllowGroups

To manage SSH access through group membership instead of editing `sshd_config`, I created a group and added both accounts:

```bash
sudo groupadd ssh-users
sudo usermod -aG ssh-users sysadmin
sudo usermod -aG ssh-users solo
```

In `/etc/ssh/sshd_config`, I removed the `AllowUsers` line and added:

```text
AllowGroups ssh-users
```

!!! note
    I removed `AllowUsers` rather than keeping both, because a user must pass every allow rule that is set.

I validated, reloaded and confirmed the effective configuration:

```bash
sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -Ei 'passwordauthentication|kbdinteractive|permitrootlogin|allowusers|allowgroups'
```

```text
permitrootlogin no
passwordauthentication no
kbdinteractiveauthentication no
allowgroups ssh-users
```

!!! info "Lab vs production"
    In this lab, `sysadmin` is the main SSH administration account, and AD accounts are not given SSH access. In production, each administrator would have their own account in `ssh-users`, so logs show who did what for tracking and audit purposes.

---

## Stage 4 – Change the default SSH port

**Goal:** Move SSH from port 22 to 2222 to reduce automated scanning noise.

!!! note
    Changing the port is not a security control on its own. It reduces log noise from automated scans, while keys, `AllowGroups` and `PermitRootLogin no` provide the real protection.

To avoid locking myself out, I added port 2222 to the sshyd_config file alongside 22 first:

```text
Port 22
Port 2222
```

Ubuntu uses socket activation for SSH: `ssh.socket` listens on the port and starts `sshd` when a connection arrives. Reloading the `ssh` service alone does not change the listening port, so I applied the change with:

```bash
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

I confirmed both ports were listening, then tested port 2222 from WS01:

```powershell
ssh -p 2222 sysadmin@192.168.150.100
```

Once port 2222 worked, I removed `Port 22`, leaving only:

```text
Port 2222
```

![SSH port changed to 2222](../assets/images/ssh_change_port.png)

I ran the same three commands again and confirmed only port 2222 was listening:

```bash
sudo ss -tln 'sport = :22'      # header only, nothing listening
sudo ss -tln 'sport = :2222'    # LISTEN
```

!!! tip
    `ss -tlnp | grep ssh` returns nothing with socket activation, because `systemd` holds the listening socket rather than `sshd`. Filtering by port number is more reliable.

Connecting without specifying a port (so the client used 22) was refused:

```text
ssh: connect to host 192.168.150.100 port 22: Connection refused
```

!!! note
    When `ufw` is enabled in the firewall topic, `2222/tcp` must be allowed **before** running `ufw enable`, or the SSH session will be cut off.

---

## Stage 5 – Configure SSH idle timeouts

**Goal:** Have the server close SSH sessions when the client stops responding.

The defaults had no client checks configured:

![ClientAlive defaults](../assets/images/ssh_client_alive_defaults.png)

I configured the following in `/etc/ssh/sshd_config`:

![ClientAlive changes](../assets/images/ssh_client_alive_changes.png)

| Setting | Effect |
| --- | --- |
| `ClientAliveInterval` | Seconds of silence before the server checks the client is still there |
| `ClientAliveCountMax` | Missed checks allowed before the server disconnects |

The session is dropped after roughly `ClientAliveInterval × ClientAliveCountMax` seconds without a response.

!!! info "Unresponsive vs idle"
    ClientAlive detects **unresponsive** clients, such as a dropped network connection. A connected but idle client still answers the checks, so its session stays open. To log out idle users, the shell variable `TMOUT` can be used, for example `TMOUT=900` in a file under `/etc/profile.d/`.

### Testing

For testing, I temporarily set `ClientAliveInterval 30`, so the timeout would happen in about a minute.

!!! failure "First test was invalid"
    My first test used a WS01 session opened on port 22 **before** I changed the ClientAlive settings. Each SSH session keeps the settings it started with, so the server never timed it out. The Windows client just reported its own network loss.

I opened a new session from WS01 on port 2222, cut WS01's network adapter in virt-manager, and searched the server logs:

```bash
sudo journalctl --since "15 min ago" | grep -iE "not responding|timeout|session closed"
```

![SSH timeout test](../assets/images/ssh_timeout_test.png)

!!! success "Server closed the session"
    ```text
    sshd-session[4006]: Timeout, client not responding from user sysadmin 192.168.150.101 port 56482
    sshd-session[3903]: pam_unix(sshd:session): session closed for user sysadmin
    ```

!!! tip
    On this OpenSSH version, the timeout is logged by `sshd-session`, so `journalctl -u ssh` does not show it. Searching the full journal does.

---

## Stage 6 – Create an SSH client alias

**Goal:** Connect with a short name instead of typing the IP address, port and user each time.

Because SSH now uses port 2222, every connection needed `ssh -p 2222 sysadmin@192.168.150.100`. On WS01, I created an SSH client config file at `C:\Users\klib\.ssh\config`:

```text
Host ubuntu
    HostName 192.168.150.100
    Port 2222
    User sysadmin
```

I can now connect with:

```powershell
ssh ubuntu
```

!!! failure "Could not resolve hostname"
    My first attempt returned:
    ```text
    ssh: Could not resolve hostname ubuntu: No such host is known.
    ```
    SSH was not reading the file.

I listed the `.ssh` folder and found Notepad had saved the file as `config.txt`, which SSH ignores:

```powershell
Get-ChildItem $env:USERPROFILE\.ssh
```

I renamed it to `config`, with no extension:

```powershell
Rename-Item $env:USERPROFILE\.ssh\config.txt config
```

I confirmed SSH was reading it without connecting:

```powershell
ssh -G ubuntu | Select-String "^hostname|^port|^user"
```

!!! note
    The alias is per user and per machine: it only applies to klib on WS01. It is a client-side shortcut and does not change any server security. The key passphrase is still required, and all server-side restrictions still apply.

---

## Final Validation Summary

| Test | Expected result | Result |
| --- | --- | :---: |
| Connect using SSH key | Successful | ✓ |
| Connect using account password | Rejected | ✓ `Permission denied (publickey)` |
| Connect as root | Rejected | ✓ |
| Connect using an unauthorised account | Rejected | ✓ |
| Connect through port 2222 | Successful | ✓ |
| Connect through port 22 | Rejected | ✓ `Connection refused` |
| Leave an unresponsive SSH connection | Disconnected after configured timeout | ✓ `Timeout, client not responding` |
| Connect using the `ssh ubuntu` alias | Successful | ✓ |

## Key Takeaways

* Always check the effective configuration with `sshd -T`. Files in `sshd_config.d/` can override `sshd_config`.
* Give every account a working key before disabling password authentication.
* `AllowGroups` manages SSH access through group membership, which scales better than listing users.
* On Ubuntu, SSH port changes need `daemon-reload` and a restart of `ssh.socket`.
* SSH configuration changes only apply to new sessions, so tests must use a fresh connection.
* A client-side `~/.ssh/config` alias saves typing the host, port and user, but it is per user and per machine.
* Keep an existing session open when changing SSH settings, and validate with `sshd -t` before reloading.
