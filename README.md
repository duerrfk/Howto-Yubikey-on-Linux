How to use a Yubikey with Linux. 

Tested with Linux (Debian 12) and Yubikey Model Security Key NFC. 

# Prerequisites

A Yubikey is required ;) 

For FIDO support as required, for instance, for storing ssh private keys on Yubikey, install FIDO tools:

```
$ sudo aptitude install fido2-tools libfido2-dev
```

To configure Yubikey from the Linux command line, install Yubikey Manager (ykman), e.g. with pipx:

```
$ sudo aptitude install libpython3-dev
$ sudo aptitude install libpcsclite-dev
$ pipx install yubikey-manager 
``` 

Test whether Yubikey Manager works and show capabilities of your key. Insert Yubikey and type:

```
$ ykman info
Device type: Security Key NFC
Firmware version: 5.7.4
Form factor: Keychain (USB-A)
Enabled USB interfaces: FIDO
NFC transport is enabled

Applications	USB          	NFC          
Yubico OTP  	Not available	Not available
FIDO U2F    	Enabled      	Enabled
FIDO2       	Enabled      	Enabled
OATH        	Not available	Not available
PIV         	Not available	Not available
OpenPGP     	Not available	Not available
YubiHSM Auth	Not available	Not available
```

FIDO capabilities are sufficient for managing SSH private keys on Yubikey.

# Setting FIDO Key Pin

To set a pin with Yubikey Manager, insert your YubiKey and type the following command:

```
$ ykman fido access change-pin
```

# SSH privat key on Yubikey with FIDO2

Supported SSH versions (check with `ssh -V`):

* OpenSSH 8.2 or later: FIDO2 hardware-backed keys
* OpenSSH 8.3 or later: supports verify-required option, which enforces user verification (PIN) for each operation

Set a FIDO pin as described above.

SSH requires askpass to ask you for the pin when the key is used:

```
$ sudo apt install ssh-askpass
```

Two types of FIDO2-backed SSH keys can be used:

* ecdsa-sk: supported on all FIDO2 Yubikeys
* ed25519-sk: modern and preferred; requires Yubikey firmware 5.2.3+

Create key stored on Yubikey, say `id_yubikey` (the key file created on the machine in this example is just a pointer to the Yubikey, where the actual key is stored):

```
$ ssh-keygen -t ed25519-sk -O resident -O verify-required -C "myyubikey"
```

Options for key generation:

* `-O verify-required`: requires both pin entry and a physical touch for every use (requires OpenSSH 8.3+).
* `-O application=ssh:<name>`: optional label if storing multiple SSH credentials
* `-C <comment>`: comment helping identifying the key

Copy public key to remote server (as usual):

```
$ ssh-copy-id ~/.ssh/id_yubikey
```

Login to remote server:

```
$ ssh -i ~/.ssh/myyubikey server
```

You should be asked for the pin of the Yubikey, and you have to touch the Yubikey (Yubikey blinks) to prove your physical presence.

To use the generated private key on another machine, insert the Yubikey on the other machine and type:

```
$ ssh-keygen -K
```

This will create a private key file on the machine, which is just a pointer to the Yubikey (the actual key always remains on the Yubikey). 

If you are using the ssh key for authentication with a Git server like Github, then you can tell ssh to use the Yubikey for authentication to this server by adding the following to `~/.ssh/config`:

```
Host github.com
    User git
    IdentityFile ~/.ssh/myyubikey
    IdentitiesOnly yes
```

Note that you are not using an ssh agent anymore since the private key should not be stored in main memory but resides on the Yubikey. 

