# SSH Config

We have to first look into the 'sshd_config' under /etc/ssh/. Open that file up and edit it using your favorite CLI text editor.

Make sure to change the parameter 'PermitRootLogin' from 'yes' to 'no'

## Logs

To access the logs, visit /var/log/secure. This will let us see the ssh attempts. Here we can see when the root attempts to log in and fails.