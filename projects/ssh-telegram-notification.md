---
title: SSH Login Notifications via Telegram (PAM)
---
# SSH Login Notifications via Telegram (PAM)

Set up instant Telegram alerts whenever an SSH session opens on a Linux server using `pam\\\_exec.so`.

## 1\. Create a Telegram Bot \& Get Your Chat ID

1. Open Telegram and message `@BotFather`.
2. Send `/newbot`, follow the prompts, and copy the **Bot API Token**.
3. Send a message to your new bot (or add it to a private group).
4. Fetch updates to find your `chat.id` (group IDs start with `-`):

```bash
   curl -s "https://api.telegram.org/bot<YOUR\\\_BOT\\\_TOKEN>/getUpdates"
   ```

## 2\. Create the Notification Script

Create `/etc/ssh/ssh-login-notify.sh`:

```bash
#!/bin/bash
\\\[ "$PAM\\\_TYPE" = "open\\\_session" ] || exit 0

BOT\\\_TOKEN="YOUR\\\_BOT\\\_TOKEN"
CHAT\\\_ID="YOUR\\\_CHAT\\\_ID"
HOSTNAME="$(hostname -f)"
DATE="$(date '+%Y-%m-%d %H:%M:%S %Z')"
IP="${PAM\\\_RHOST:-local}"

TEXT="SSH login: ${PAM\\\_USER} on ${HOSTNAME} from ${IP} at ${DATE}"

curl -sS --max-time 10 -X POST "https://api.telegram.org/bot${BOT\\\_TOKEN}/sendMessage" \\\\
  --data-urlencode "chat\\\_id=${CHAT\\\_ID}" \\\\
  --data-urlencode "text=${TEXT}" >/dev/null
```

Restrict file ownership and permissions so only `root` can read the bot token:

```bash
sudo chown root:root /etc/ssh/ssh-login-notify.sh
sudo chmod 0700 /etc/ssh/ssh-login-notify.sh
```

## 3\. Hook the Script into PAM

1. Verify `UsePAM yes` is enabled in `/etc/ssh/sshd\\\_config`.
2. Back up `/etc/pam.d/sshd` and append the `pam\\\_exec.so` directive to the file (do not run `session ...` directly as a shell command):

```bash
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
echo 'session optional pam\\\_exec.so /etc/ssh/ssh-login-notify.sh' | sudo tee -a /etc/pam.d/sshd
```

3. Verify the line was added cleanly:

```bash
tail -n 5 /etc/pam.d/sshd
```

## 4\. Test Safely

1. **Keep your current SSH session open** as a fallback while testing.
2. Open a **second** SSH connection to the server.
3. Confirm you log in normally and receive the Telegram notification.

## Key Takeaways \& Notes

* **Why `optional` instead of `required`?** Using `optional` ensures SSH logins are never blocked if Telegram's API is unreachable or `curl` times out.
* **Why PAM instead of `/etc/profile.d`?** PAM triggers on all SSH sessions (including `scp`, `sftp`, and port forwarding), whereas `/etc/profile.d` only runs for interactive shells.
* **PAM Environment Variables:** `pam\\\_exec` automatically exposes `$PAM\\\_TYPE`, `$PAM\\\_USER`, and `$PAM\\\_RHOST` to the executed script.

