---
author: Julian-Samuel Gebühr
date: 17. March 2020
title: Using SSH Keys
---

Adapted from https://manual.uberspace.de/basics-ssh.html

# Install and run Open-SSH Server

Start by installing the necessary software

```
$ sudo apt-get install openssh-server 
```

Make a copy of the default configuration as you will make changes to this file.
```
$ sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.factory-defaults
```

Now you can connect to your computer from another machine. Try this by using 

```
$ ssh username@134.2.117.XXX
```

from your remote machine



# Working with keys

Logging in with keys is the preferred way of authentication over password-based logins. For every client that should be able to connect you’re generating a key pair (consisting of a public key which you deposit on your Lab Computer, and a password-protected private key which should never leave the device it’s generated on, except for backup purposes). It’s best practice to generate a separate key pair for every device you’re using; you can allow as many SSH keys to access your account as you like, and using different keys makes it easy to e.g. remove a single key if one of your devices gets lost.

## Using OpenSSH

Generate a key pair on your local system - you can safely accept the default filename if you don’t have a key pair yet. You have to enter a passphrase blindly, this is correct and intended. You have to enter it twice to make sure it’s entered without any typos.
```
[localuser@localhost ~]$ ssh-keygen -t ed25519 -a 100
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/localuser/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/localuser/.ssh/id_ed25519.
Your public key has been saved in /home/localuser/.ssh/id_ed25519.pub.
The key fingerprint is:
SHA256:fpfpfpfpfpfpfpfpfpfpfpfpfpfpfpfpfpfpfpfpfpf localuser@localhost
The key's randomart image is:
+--[ED25519 256]--+
| . . . . . . . . |
| . . . . . . . . |
| . . . . . . . . |
| . . . . . . . . |
| . . . . . . . . |
| . . . . . . . . |
| . . . . . . . . |
| . . . . . . . . |
| . . . . . . . . |
+----[SHA256]-----+

```
Now you have to put the contents of the id_ed25519.pub file (not those of the id_ed25519 which contains your private key) into the ~/.ssh/authorized_keys file on your Lab Computer. You can use either the ssh-copy-id command. Here’s how it looks using ssh-copy-id - when you’re asked for a password, it’s not the passphrase of your key (you only need this passphrase when connecting with the key) but the conventional SSH password of your Lab Computer.

```
[localuser@localhost ~]$ ssh-copy-id -i ~/.ssh/id_ed25519.pub <username>@134.2.117.XXX
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "id_ed25519.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter
out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted
now it is to install the new keys
Password:

Number of key(s) added: 1
```

Now try logging into the machine, with:   "ssh <username>@134.2.117.XXX"
and check to make sure that only the key(s) you wanted were added.

From now on you’d have to enter the passphrase of your private key whenever you’re about to connect to an account where this key is used, but: Most Linux distributions have already set up ssh-agent for you. This is a program running in the background, started upon login, holding your unencrypted key in memory (not on disk) as long as your local session lasts. This means that until you reboot your local system, you only need to unlock your private key once irrespective of how many destinations you’re using it for. Simply add your private key to the agent’s keyring:

```
[localuser@localhost ~]$ ssh-add ~/.ssh/id_ed25519
Enter passphrase for ~/.ssh/id_ed25519:
Identity added: ~/.ssh/id_ed25519 (localuser@localhost)
```

And that’s it! If ssh-agent unexpectedly is not preconfigured on your local system, please refer to your operating system’s documentation on how to do it (different operating systems use slightly different ways to achieve this).

## Using PuTTY/PuTTYgen/Pageant

PuTTY itself is only a SSH terminal client, but the author also provides the PuTTYgen tool to generate key pairs.

### Generating a key pair

Start PuTTYgen. The basic key generation dialog opens.

Please make sure that “ED25519” is the selected key type.

Click on the “Generate” button to start the process of key generation. You have to move your mouse over the blank area to generate some randomness. When done, a box titled “Public key for pasting into OpenSSH authorized_keys file” is shown with a bunch of characters. Please select the whole content of this box and copy it to the clipboard (Ctrl+C).

Please enter a passphrase both into the “Key passphrase:” and “Confirm passphrase:” text boxes.

Now save both your public and your private key file with the respective buttons. You’re free to chose any filename you want, but for convention we suggest to use a .pub extension for your public key file and a .ppk extension for your private key file.

### Put the public key in place

Put this public key into the ~/.ssh/authorized_keys file of your Lab Computer.

Your work with PuTTYgen is done here and you can safely close it. Let’s head over to PuTTY!
Connecting with your private key

If you already have a session for profile created, load it (just load, don’t connect yet).

Head over to “Connection | SSH | Auth” in the tree menu on the left. Click on the “Browse…” button next to the “Private key file for authentication:” text box and select your private key file (that one with the .ppk extension).

Get back to “Session” in the tree menu on the left and save your freshly changed session.

From now on PuttY won’t ask you for your password (that password that you set on your Lab Computer) but for your passphrase (the passphrase that you entered when generating the key pair with PuTTYgen). While that’s more secure than before, it doesn’t provide more comfort. Enter Pageant!
Have Pageant remember your passphrase

To prevent having to enter your private key’s passphrase over and over again, you can use the Pageant tool of the same author like PuTTY. It keeps your unencrypted key in memory (not on disk) so you only have to unlock it once per local session.

Start Pageant. A small icon in your tray will appear, showing an icon of a computer with a hat.

Double-click on the icon and a window with a list of keys will appear (for now, this list is empty).

Click on “Add Key” and select your private key file (that one with the .ppk extension). You have to enter your passphrase to unlock the key.

And that’s it! From now on, whenever PuTTY tries to login with your private key, Pageant happily serves that key so you don’t have to enter any password or passphrase.

# Using connection multiplexing

When using SSH, connecting is the most resource-consuming part of the session because that’s where the more complicated parts of the crypto stuff happen. If you find yourself in the situation that you need to open many SSH connections to the same destination (both in parallel or serialized), you should definitely use connection multiplexing (OpenSSH) respectively connection sharing (PuTTY). Common use cases are tools like Integrated Development Environments (IDE) which talk to remote Git repositories by SSH as well as configuration management tools like Ansible which heavily rely on SSH to execute many commands.

Using connection multiplexing/sharing, only the very first connection needs to do the complicated part of the crypto stuff. Any further connection will simply hop on the already existing, already authenticated session, opening another channel which acts like a session on its own but is reusing the same connection.

## Using OpenSSH

Simply put this into your local ~/.ssh/config file:

```
Host *
  ControlMaster auto
  ControlPersist yes
  ControlPath ~/.ssh/socket-%r@%h:%p
```

When opening a connection as <username> to 134.2.117.XXX, OpenSSH will first check if there is a local socket named ~/.ssh/socket-<username>@134.2.117.XXX:22 and hop on it. If there isn’t such a local socket, it will connect as usual, providing such a socket for any further connection.

## Using PuTTY

Header over to “Connections | SSH” in the tree menu on the left. Enable the checkbox at “Share SSH connections if possible”.

If you’re working with session profiles, you can also load a session of your choice (don’t double-click it, but click its name once, then click “Load”), activate the connection sharing setting, then save the session again.

When opening your first connection to a host, PuTTY will ask you for your password as usual (or login with your key). If you’re now choosing “Duplicate session” from the window menu you’ll get another session immediately, showing “Reusing a shared connection to this server” right before your prompt to indicate you’re on a reused connection.

# Disable Password Authentication

Now start to configure the server by editing the config File. Use your favorite  TextEditor e.g.
Nano.

```
$ sudo nano /etc/ssh/sshd_config
```

and search for this.

```
# Change to no to disable tunnelled clear text passwords
#PasswordAuthentication no <- uncomment this line
```

Uncomment the second line, close the document (Ctrl+x in Nano) and restart the ssh service `systemctl restart sshd`.