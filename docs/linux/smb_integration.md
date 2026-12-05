# Linux-to-Windows SMB Integration

This guide explains how to set up persistent, read-only SMB file sharing between a Linux server and a Windows Server using Active Directory authentication and CIFS.

## Prerequisites

- Active Directory domain
- Windows Server with a shared folder
- Linux server with `cifs-utils` and `smbclient` packages installed

## Configuration Steps

1. Create a dedicated AD service account
2. Configure Windows share and NTFS permissions
3. Create and secure a Linux credentials file
4. Test SMB authentication with `smbclient`
5. Create a Linux mount point directory
6. Mount the Windows share with CIFS
7. Verify file access
8. Configure persistent mounting with `/etc/fstab`
9. Test automatic mounting and verify persistence

## Detailed Steps

# Linux-to-Windows SMB Integration

To mount the `\\WIN-FD0SR0GQS6P\Shares` share I set up earlier on Windows, I had to install the `cifs-utils` package on the Ubuntu server and edit `/etc/fstab` to make the mount persistent across reboots.

Here are the steps:

1. Install the CIFS utilities:

   ```bash
   sudo apt update
   sudo apt install cifs-utils
   ```

2. Create a directory to be the mount point:

   ```bash
   sudo mkdir /mnt/win-shares
   ```

3. Create a dedicated AD service account – Created `svc_linux_smb` in Active Directory instead of using the Domain Administrator account. It is in the Managed Service Account Container.

4. Configure Windows share permissions – Granted the service account Read access to the Shares folder.

5. Configure NTFS permissions – Granted Read & Execute, List Folder Contents and Read permissions.

6. Modify the Linux credentials file – Created `/root/.smbcredentials` containing the AD username, password and domain.

   ```
   username=svc_linux_smb
   password=YOUR_PASSWORD
   domain=EARTH
   ```

7. Secure credentials file – Restricted access using:

   ```bash
   sudo chmod 600 /root/.smbcredentials
   ```

8. Install Samba client utilities – Installed `smbclient` on Linux to test SMB authentication and connectivity independently of the CIFS mount.

   ```bash
   sudo apt install smbclient
   ```

9. Test SMB authentication – Used `smbclient` to authenticate against the Windows share: (validated it worked as I saw the `smb: \>` prompt)

   ```bash
   smbclient //win-fd0sr0gqs6p/Shares -U 'EARTH\svc_linux_smb'
   ```

10. Mount the Windows share – Used CIFS with SMB 3.0 and read-only permissions:

    ```bash
    sudo mount -t cifs //win-fd0sr0gqs6p/Shares /mnt/win-shares \
    -o credentials=/root/.smbcredentials,vers=3.0,ro
    ```

11. Verify file access – Used `ls` to confirm Linux could view the contents of the Windows file share.

12. Unmount the share – Tested disconnecting the SMB share:

    ```bash
    sudo umount /mnt/win-shares
    ```

13. Configure persistent mounting – Added the CIFS mount configuration to `/etc/fstab`, including credentials, SMB 3.0, read-only (`ro`), network dependency (`_netdev`) and non-failing boot (`nofail`).

14. Reload systemd configuration:

    ```bash
    sudo systemctl daemon-reload
    ```

15. Test automatic mounting:

    ```bash
    sudo mount -a
    ```

16. Verify persistent mount – Used `ls /mnt/win-shares` to confirm the share mounted and its contents remained accessible.

Final result: Successfully configured persistent, read-only SMB file sharing between a Linux server and Windows Server using Active Directory authentication and CIFS.

## Conclusion

By following these steps, you can securely integrate SMB file sharing between Linux and Windows servers, allowing read-only access to Windows shares from Linux using Active Directory authentication.

The Common Internet File System (CIFS) is an implementation of the Server Message Block (SMB) protocol, which enables file and printer sharing between Windows and Linux systems. CIFS is necessary for Linux servers to access and manipulate files on Windows shares, as it facilitates the cross-platform communication and authentication required for seamless file management.

My dedicated Linux SMB service account (`svc_linux_smb`) does not need to be used for interactive logins. Its purpose is to provide an identity that Linux can use when authenticating against my Windows Server Active Directory environment. The account effectively works in the background.

For my homelab, the key principle is:
Use service accounts for specific services and tasks, not for everyday human administration.
