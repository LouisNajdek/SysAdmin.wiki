I first opened the dhcp01 VM, and inputted the following command while root.

`vi /etc/ssh/sshd_config`

I then edited the PermitRootLogin entry from "yes" to "no", removing the "#" in front to un-comment it.

Before: #PermitRootLogin yes

After: #PermintRootLogin no

I restarted ssh through systemctl restart sshd.

I then tried to ssh in as root, and was unable to.

Vi commands: control C to insert, :wq to write and quit