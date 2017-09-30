# Setting up GitHub (git-bash) on Windows 10

## Overview:
***
* In this document I show how to download and setup git-bash on Windows 10 thereby enabling you the user to use git on a Windows PC.
* This material was put together using git-2.14.2-32-bit on Windows 10.0.14393

## High Level Process:
***
1. Download Git
2. Run the installer, install git-bash
3. Generate your SSH keys
4. Upload your SSH keys to GitHub
5. Setup your SSH config file
6. Validate your SSH connection to GitHub
7. Clone a repository
8. Setup your Git Identity
9. Add some files to the repository

## 1. Download Git 
***
![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/01-git-download.png)

## 2. Installation:
***
### a. Run the installer, install git-bash
![GNU License](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/02-git-installer.png)

### b. Choose Options
* Add the Windows Explorer Integrations:
** Git Bash Here
** Git GUI Here

![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/03-git-installer-options.png)

### c. Specify use Git Bash
![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/04-git-installer-gitbash.png)

### d. Specify use OpenSSH
![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/05-git-installer-openssh.png)

### e. Use the OpenSSL Library
https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/06-git-installer-openssl.png

### f. Specify UNIX style line endings
![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/07-git-installer-crlf-unix.png)

### g. Specify Terminal Emulation
* Use MinTTY

![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/08-git-installer-MinTTY.png)

### h. Specify Extra Options:
* File System Caching
* Git Credential Manager

![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/09-git-installer-extra-options.png)

### i. Install
![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/10-git-installer-running.png)
![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/screen-shots/11-git-installer-done.png)

## 3. Generate your SSH keys
***
    ahbaidg@ahbaid MINGW32 ~
    $ pwd
    /c/Users/ahbaidg

    ahbaidg@ahbaid MINGW32 ~
    $ mkdir -p .ssh

    ahbaidg@ahbaid MINGW32 ~
    $ ssh-keygen.exe -t rsa
    Generating public/private rsa key pair.
    Enter file in which to save the key (/c/Users/ahbaidg/.ssh/id_rsa): github_rsa
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again:
    Your identification has been saved in github_rsa.
    Your public key has been saved in github_rsa.pub.
    The key fingerprint is:`
    SHA256:F0VXERJ5RfIWVdsxGXob/d9K93+HP4b9fwKDLpVp4HE ahbaidg@ahbaid`
    The key's randomart image is:`
    +---[RSA 2048]----+`
    |           .oo=X#|`
    |           . oo=B|`
    |          .  ..+=|`
    |        o E.  ..+|`
    |       .S+.+   ..|`
    |        ..* o   o|`
    |         +   o+.+|`
    |        . .  oo*=|`
    |         .    oo#|`
    +----[SHA256]-----+`

    ahbaidg@ahbaid MINGW32 ~
   $ ls -al github*
   -rw-r--r-- 1 ahbaidg 197121 1679 Sep 30 12:45 github_rsa
   -rw-r--r-- 1 ahbaidg 197121  396 Sep 30 12:45 github_rsa.pub
   
   ahbaidg@ahbaid MINGW32 ~
   $ mv github* .ssh
   
   ahbaidg@ahbaid MINGW32 ~
   $ cd .ssh; pwd
   /c/Users/ahbaidg/.ssh
   
   ahbaidg@ahbaid MINGW32 ~/.ssh
   $ ls -al
   total 21
   drwxr-xr-x 1 ahbaidg 197121    0 Sep 30 12:45 ./
   drwxr-xr-x 1 ahbaidg 197121    0 Sep 30 12:45 ../
   -rw-r--r-- 1 ahbaidg 197121 1679 Sep 30 12:45 github_rsa
   -rw-r--r-- 1 ahbaidg 197121  396 Sep 30 12:45 github_rsa.pub
   
   ahbaidg@ahbaid MINGW32 ~/.ssh
   $ cat github_rsa.pub
   ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC7mXqWjmIaD8p7Lmhgycw8Iscy3knMsXntkET6JkP1ikwSwUuMdi8m+hdaCfp6U+be1hqvvRa6uWAlPrSbtd6a7BvPyc2O6nppAMiZgsQj7iXfKtpWHPY7K83h9NxtsY6+sb2Oc0QpXZCOzXjUz32b+4ZE6tTTIPkMLGyWXsSoX2H0RXe4pfsqREKbpFPCx8pYa2CcPWzLfGZeGgK77EqOw/8o3LWBq7unC3fMjCqCC7gOY2uzJbK1UBW5I/gWXK0jpH/06IvLhecegKusH8EJ5nbBLMxxiv6SAtVSSmlfKErO7xDK6TIQs1lfeG0nnFoIXELTnkMPpgqtYDnMGYpB ahbaidg@ahbaid


## 4. Upload your SSH keys to GitHub
***
### a. Go to your GitHub Settings
![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/github/01-github-settings.png)

### b. Create a New SSH Key, 
* Use the RSA key you generated earlier and paste it in here

![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/github/03-github-newkey.png) 

### c. Generate the clone SSH location
* Select the SSH option
* Copy it to your clipboard

![](https://github.com/ahbaid/GitHUbSetupOnWindows10/blob/master/github/05-github-clone-ssh.png)


## 5. Setup your SSH config file
***
* Specify the Identity file
    ahbaidg@ahbaid MINGW32 ~/.ssh
    $ cat ~/.ssh/config
    Host github.com
       HostName github.com
       IdentityFile ~/.ssh/github_rsa
 
    ahbaidg@ahbaid MINGW32 ~/.ssh
    $ cd
    
    ahbaidg@ahbaid MINGW32 ~
    $ pwd
    /c/Users/ahbaidg

## 6. Validate your SSH connection to GitHub
***
     ahbaidg@ahbaid MINGW32 ~
     $ ssh git@github.com
     PTY allocation request failed on channel 0
     Hi ahbaid! You've successfully authenticated, but GitHub does not provide shell access.
     Connection to github.com closed.
    
## 7. Clone a Repository
***
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git
    $ pwd
    /x/AHBAID/git
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git
    $ git init
    Initialized empty Git repository in X:/AHBAID/git/.git/
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git (master)
    $ git clone git@github.com:ahbaid/GitHUbSetupOnWindows10.git
    Cloning into 'GitHUbSetupOnWindows10'...
    remote: Counting objects: 3, done.
    remote: Compressing objects: 100% (2/2), done.
    remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
    Receiving objects: 100% (3/3), done.
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git (master)
    $ ls -al
    total 37812
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:21 ./
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:16 ../
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:20 .git/
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 12:50 commands/
    -rwxr-xr-x 1 ahbaidg 197121 38569136 Sep 30 11:15 Git-2.14.2-32-bit.exe*
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:19 github/
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:21 GitHUbSetupOnWindows10/
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 12:40 screen-shots/

## 8. Setup your Git Identity
***
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ git config --global user.email "ahbaid@gmail.com"
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ git config --global user.name "Ahbaid Gaffoor"

## 9. Add some files to the repository
***
### a. Move some files in
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git (master)
    $ ls -al
    total 37812
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:21 ./
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:16 ../
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:20 .git/
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 12:50 commands/
    -rwxr-xr-x 1 ahbaidg 197121 38569136 Sep 30 11:15 Git-2.14.2-32-bit.exe*
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:19 github/
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 13:21 GitHUbSetupOnWindows10/
    drwxr-xr-x 1 ahbaidg 197121        0 Sep 30 12:40 screen-shots/
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git (master)
    $ cd GitHUbSetupOnWindows10/
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ mv ../commands .
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ mv ../screen-shots .
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ mv ../github .
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ ls -al
    total 25
    drwxr-xr-x 1 ahbaidg 197121  0 Sep 30 13:25 ./
    drwxr-xr-x 1 ahbaidg 197121  0 Sep 30 13:25 ../
    drwxr-xr-x 1 ahbaidg 197121  0 Sep 30 13:21 .git/
    drwxr-xr-x 1 ahbaidg 197121  0 Sep 30 13:24 commands/
    drwxr-xr-x 1 ahbaidg 197121  0 Sep 30 13:19 github/
    -rw-r--r-- 1 ahbaidg 197121 82 Sep 30 13:21 README.md
    drwxr-xr-x 1 ahbaidg 197121  0 Sep 30 12:40 screen-shots/
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ pwd
    /x/AHBAID/git/GitHUbSetupOnWindows10

## b. Check Status - See Files
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ git status
    On branch master
    Your branch is up-to-date with 'origin/master'.
    
    Untracked files:
      (use "git add <file>..." to include in what will be committed)
    
            commands/
            github/
            screen-shots/
    
    nothing added to commit but untracked files present (use "git add" to track)

## c. Add the files to Git & Validate with Git Status
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ git add .
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ git status
    On branch master
    Your branch is up-to-date with 'origin/master'.
    
    Changes to be committed:
      (use "git reset HEAD <file>..." to unstage)
            new file:   commands/01-ssh-keys-generation.rtf
            new file:   commands/01-ssh-keys-generation.txt
            new file:   commands/02-clone-repository.rtf
            new file:   commands/02-clone-repository.txt
            new file:   github/01-github-settings.png
            new file:   github/02-github-newkey.png
            new file:   github/03-github-newkey.png
            new file:   github/04-github-sshkeys.png
            new file:   github/05-github-clone-ssh.png
            new file:   screen-shots/01-git-download.png
            new file:   screen-shots/02-git-installer.png
            new file:   screen-shots/03-git-installer-options.png
            new file:   screen-shots/04-git-installer-gitbash.png
            new file:   screen-shots/05-git-installer-openssh.png
            new file:   screen-shots/06-git-installer-openssl.png
            new file:   screen-shots/07-git-installer-crlf-unix.png
            new file:   screen-shots/08-git-installer-MinTTY.png
            new file:   screen-shots/09-git-installer-extra-options.png
            new file:   screen-shots/10-git-installer-running.png
            new file:   screen-shots/11-git-installer-done.png

## d. Commit the files
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ git commit -m "Setting up new files"
    [master ed4a1cc] Setting up new files
     20 files changed, 102 insertions(+)
     create mode 100644 commands/01-ssh-keys-generation.rtf
     create mode 100644 commands/01-ssh-keys-generation.txt
     create mode 100644 commands/02-clone-repository.rtf
     create mode 100644 commands/02-clone-repository.txt
     create mode 100644 github/01-github-settings.png
     create mode 100644 github/02-github-newkey.png
     create mode 100644 github/03-github-newkey.png
     create mode 100644 github/04-github-sshkeys.png
     create mode 100644 github/05-github-clone-ssh.png
     create mode 100644 screen-shots/01-git-download.png
     create mode 100644 screen-shots/02-git-installer.png
     create mode 100644 screen-shots/03-git-installer-options.png
     create mode 100644 screen-shots/04-git-installer-gitbash.png
     create mode 100644 screen-shots/05-git-installer-openssh.png
     create mode 100644 screen-shots/06-git-installer-openssl.png
     create mode 100644 screen-shots/07-git-installer-crlf-unix.png
     create mode 100644 screen-shots/08-git-installer-MinTTY.png
     create mode 100644 screen-shots/09-git-installer-extra-options.png
     create mode 100644 screen-shots/10-git-installer-running.png
     create mode 100644 screen-shots/11-git-installer-done.png
    
    ahbaidg@ahbaid MINGW32 /x/AHBAID/git/GitHUbSetupOnWindows10 (master)
    $ git status
    On branch master
    Your branch is ahead of 'origin/master' by 1 commit.
      (use "git push" to publish your local commits)
    
    nothing to commit, working tree clean


