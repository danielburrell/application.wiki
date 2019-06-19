# Publishing artifacts to Maven central.
A step by step guide to publishing new versions of this library to maven.

## Prerequisites
### Git SSH
The maven release plugin needs to push. The push command is must be run from Git CMD, you must have your Github SSH key configured (Installed in Github, and the private key installed locally). You can confirm if you have your private key configured by following these instructions [[https://help.github.com/articles/checking-for-existing-ssh-keys/#platform-windows]]

### GPG on Windows (see further down for mac)

Kleopatra and GPG are now installed as part of the gpg4win-3.0.3 install. The installation should add the "C:\Program Files (x86)\Gpg4win\..\GnuPG\bin" entry to the Path variable in the System variables section. Add the path to GPG Confirm that gpg is installed by checking the version at the **Git Shell** prompt:

```
D:\Users\terabyte> gpg --version
```

Expected output:

```
C:\Users\terabyte\Documents\GitHub\application>gpg --version
gpg (GnuPG) 2.2.4
libgcrypt 1.8.2
Copyright (C) 2017 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Home: C:/Users/terabyte/AppData/Roaming/gnupg
Supported algorithms:
Pubkey: RSA, ELG, DSA, ECDH, ECDSA, EDDSA
Cipher: IDEA, 3DES, CAST5, BLOWFISH, AES, AES192, AES256, TWOFISH,
        CAMELLIA128, CAMELLIA192, CAMELLIA256
Hash: SHA1, RIPEMD160, SHA256, SHA384, SHA512, SHA224
Compression: Uncompressed, ZIP, ZLIB, BZIP2
...
```

Confirm the developer keys have been imported via Kleopatra earlier as part of the dev installation using this command at the Git Shell prompt:

```
gpg --list-keys
```

Expected output:

```
D:\Users\terabyte> gpg --list-keys
pub   2048R/E76B7011 2014-11-15
uid       [ultimate] Daniel Burrell (Release Owner) <daniel@solong.co.uk>
....
```

If you don't see the keys present, install Kleopatra, then import the keys from secure storage.

### GPG on Mac.
```bash
brew install gnupg
which gpg
gpg --version
gpg --list-keys
gpg --import ~/path/to/secure/storage/developer@solong.co.uk.asc 
gpg --list-keys

```
### Maven settings.xml

Confirm your settings file is present and contains the correct login information:

**D:\Users\username\\.m2\settings.xml**

```xml
<settings>
  <servers>
    <server>
      <id>ossrh</id>
      <username>sonatypeusername</username>
      <password>sonatypepassword</password>
    </server>
    <server>
        <id>github</id>
        <username>daniel.burrell@gmail.com</username>
        <privateKey>47871596033c3e91d071cd1dbfa656daf8213be4</privateKey>
    </server>
  </servers>
</settings>
```

Confirm an external Maven installation is present on the Path variable:
```
mvn --version
```

Expected Output:
```
Apache Maven 3.2.3 (xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx; 2014-08-11T21:58:1
0+01:00)
Maven home: D:\apache-maven-3.2.3\bin\..
Java version: 1.8.xxxx, vendor: Oracle Corporation
Java home: C:\Program Files\Java\jdk1.8.xxxx\jre
Default locale: en_GB, platform encoding: Cp1252
OS name: "windows 7", version: "6.1", arch: "amd64", family: "dos"
```

If not, download and install maven to this directory 
**D:\apache-maven-3.2.3**
and add it to the windows PATH variable so that running the version check above works.

## Before Publishing
Ensure that your changes have been committed to Git in full, with a -SNAPSHOT tag. In the event of a build failure in the instructions below, delete the backup, set the -SNAPSHOT to be what it was, recommit and retry.

## Publishing
At the git shell, cd into the project directory (workspace\application) and execute the following commands (accepting all the defaults by pressing enter when prompted):

```
mvn clean deploy
mvn release:clean release:prepare
mvn release:perform
```

This will publish the artifact, solidify the release tag, and increment the snapshot number. Be sure to recommit the new snapshot to git afterwards.

## Artifacts
Artifacts can be managed at https://oss.sonatype.org/