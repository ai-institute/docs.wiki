### Login

The entry point of the cluster is `aiorion`. It can be found at `aiorion.ai.stonybrook.edu`.

You can log into the cluster using ssh. The credentials you should use are your SBU NetID and password.
`ssh` runs on `port 130`.

It is recommended that you copy an ssh public key to the server using: `ssh-copy-id`.
This will allow you to bypass typing your login details each time you wish to login.

#### Creating an ssh shortcut
You can create an entry in your local `~/.ssh/config` file.

```
$ vim ~/.ssh/config
```

Add the following lines:

```
Host aiorion
Hostname aiorion.ai.stonybrook.edu
User YOUR_NETID
ForwardX11 yes
Port 130
```

#### First Login

The first time you log in your account is created. Hence, it may take a few minutes for all the necessary setup to complete before you can use the system.
