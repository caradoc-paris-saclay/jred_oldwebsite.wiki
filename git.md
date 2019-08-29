# Git

## Table of contents

1. [Downloading the *jred* repository](#downloading_repo)
2. [Working with ssh](#working_ssh)
 - [Linux & Mac OSX](#linux_max)
 - [Windows](#windows)
 - [Adding the public ssh key to Github](adding_ssh_github)
 - [Switching from HTML to SSH](#switching_html_ssh)


<a name="downloading_repo"></a>
## Downloading the *jred* repository
```
git clone git@github.com:atacs-centralesupelec/jred.git
```

<a name="working_ssh"></a>
## Working with ssh

<a name="linux_max"></a>
### Linux & Mac OSX

If you already have added an ssh key to you github.com account, then you can proceed directly to the sub-section [3) Clone repository](#clone_repo_linux_mac).

Steps :

1. [Check is `~/.ssh` exist](#check_ssh_linux_mac)
2. [Generate and link ssh keys with your Github account](#setup_ssh_linux_mac)
3. [Seting up an ssh config](#config_ssh_linux_mac)
4. [Clone repository](#clone_repo_linux_mac)

<a name="check_ssh_linux_mac"></a>
**1) Check is `~/.ssh` exist**

Check if you have an `~/.ssh` folder:

```
cd ~/.ssh
```

If it returns the message:

`cd: .ssh: No such file or directory`

Then proceed to create one using the following commands :

```
mkdir ~/.ssh
chmod 700 ~/.ssh
```

<a name="setup_ssh_linux_mac"></a>
**2) Generate and link ssh keys with your Github account**

First, got to your ssh folder:

```
cd ~/.ssh
```

Then let's create a private/public ssh key pair using the rsa encryption:

```
# replace username by your Github username
# this is just a naming convention for your machine
ssh-keygen -t rsa -b 4096 -f github_rsa_username
```
You will be asked to enter a *passphrase*. This *passphrase* is independent of your Gihub account and of you computer login password. It is meant only to unlock the access to the ssh private key.

Now you should have a couple of ssh keys:

```
ls | grep "github_rsa"
> github_rsa_username	
> github_rsa_username.pub
```

The `github_rsa_username.pub` is the public key that you will copy and add to your Github account. The other file is your private key and you should never copy it to your clipboard (like when you do `ctrl+c` or call the function `pbcopy`).

Now, let's copy the public key to your clipboard and let's add it to your github.com account.

To copy to the clipboard, you can either open the public key file in a graphic text editor, or use the following command if `pbcopy`is installed :

```
pbcopy < ~/.ssh/github_rsa_username
```

Now, go to the section [Add the public ssh key to Github](#adding_ssh_github) before proceeding to the next session.

<a name="config_ssh_linux_mac"></a>
**3) Setting up an ssh config for the project**

Here, we will try to make our life easier so that we don't have to specify all the time our git username nor have to enter our ssh passphrase when we push to Github.

--
**Passphrase**

Let's add a reference to our ssh private key to the `ssh-agent`.

First we need to start the `ssh-agent`.

```
# start the ssh-agent in the background
$ eval $(ssh-agent -s)
```

Then we add the key to the agent.

On **Linux**

```
ssh-add ~/.ssh/github_rsa_username
```

On **Max OSX**

```
ssh-add -K ssh-add ~/.ssh/github_rsa_username

```

---
**SSH config file**

Then let's create a **config** file to make your life easier. This is particularly usefull if you have several ssh account (or will have other ssh account). Therefore, we will create a config specific for Github. Since we gave a special name to our ssh key pair, this will also provide git with the knowledge of which key to use for the connection. From experience, such config files are especially useful under Mac OSX.

First, let's make sure that a config file exists.

```
cd ~/.ssh
touch config # doesn't erase the file if it exsits
opent config # open a text editor
```


Now copy-paste the following lines and replace `your_user_name` with your actual github username, the same as the one used when you log in github.com. Also, replace `github_rsa_username` with the name of the file containing your private key:

On **Linux**

```
Host *
 AddKeysToAgent yes
Host github
 HostName github.com
 User your_user_name
 IdentityFile ~/.ssh/github_rsa_username
```

On **Max OSX**

The `AddKeysToAgent`and `UseKeychain`are required to permanently add the the private keys to the ssh keychain manager between reboots.

```
Host *
 AddKeysToAgent yes
 UseKeychain yes
Host github
 HostName github.com
 User your_user_name
 IdentityFile ~/.ssh/github_rsa_username
```

Note: `IgnoreUnknown UseKeychain` could be added to the **config** file to make a common config file between linux and Mac OSX.

<a name="clone_repo_linux_mac"></a>
***4) Clone repository***

You can clone the repository directly from SmartGit or do it from the terminal using the following instructions.

First `cd` to the location where you want to import the repository.

Then, just do:

```
git clone git@github.com:atacs-centralesupelec/jred.git
```

If you want to change the repository folder name, you can use:

```
git clone git@github.com:atacs-centralesupelec/jred.git folder_name
```

To make locally set your username and e-mail adress with respect to the git repo, use the following line in the repo folder:

```
git config user.name "Your Name Here"
git config user.email your@email.com
```

<a name="windows"></a>
### Windows

Steps:

1. [Check if PuTTY is installed](#check_putty)
2. [Generate and link ssh keys with your Github account](#setup_ssh_windows)
3. [Clone repository](#clone_repo_windows)

<a name="check_putty"></a>
**1) Check if PuTTY is installed**

Go to Windows `Start menu → All Programs → PuTTY`.

It it is not installed, you can find it here:

[Download PuTTY](https://www.putty.org)

Choose the "MSI (‘Windows Installer’)" with the bit version that correspond to your computer (should be 64-bit for year > 2019).

<a name="setup_ssh_windows"></a>
**2) Generate and link ssh keys with your Github account**

Go to Windows `Start menu → All Programs → PuTTY→ PuTTYgen`

Then set the parameters to `rsa` and change the number of bits to `4096`. See on the following picture where you need to make the modifications.

![](./images/puttygen_settings.png)

Then click on `Generate`.

When you get to the following window, set you `passphrase`. This `passphrase` is independent of your Gihub account and of you computer login password. It is meant only to unlock the access to the ssh private key. Then you should save your `public key` and `private key` using the two buttons on the window. For your information, the public key, can be later regenerated by loading the private key (by clicking Load).

![](./images/puttygen_after_generate.png)

Then select with your mouse the content inside the main box called `Public key for pasting into OpenSSH authorized_keys file:`. Then `right-click` to open a drop down menu and select `copy`.

Now, to add this public key to you Github account, go to the next section [Add the public ssh key to Github](#adding_ssh_github).

<a name="clone_repo_windows"></a>
**3) Clone repository**

Directly clone the repository from [SmartGit](https://www.syntevo.com/smartgit/).

<a name="adding_ssh_github"></a>
### Adding the public ssh key to Github

Make sure you have followed the steps from the previous section (at least the end of step 2.)

1) In order to add the public key to your Github account follow this link :

[Github ssh user settings](Then go to https://github.com/settings/keys) 

The link should have taken you to the *SSH and GPG keys* menu of your github.com account.

2) Click on the link `New SSH Key`and paste the public key inside the **Key** box, add a **Title** (it can be the file name) and click on `Add SSH Key`.
 
And it is done.

Links to :

- [Linux and Mac OSX  - Step 3: "Seting up an ssh config"](#config_ssh_linux_mac)
- [Windows - Step 3: "Clone repository"](#clone_repo_windows)

<a name="switching_html_ssh"></a>
### Switching from HTML to SSH

We assume that you already have an ssh-key



### 3. First commit

## Useful Commands

## Useful Softwares

- [SmartGit](https://www.syntevo.com/smartgit/)