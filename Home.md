# Developer Guide

## Publishing artifacts to Maven central.

###Prerequisites
Confirm that gpg is installed by checking the version at the **Git Shell** prompt:

```
Microsoft Windows [Version 6.1.7601]
Copyright (c) 2009 Microsoft Corporation.  All rights reserved.

D:\Users\terabyte> gpg --version
```

Expected output:

```
gpg (GnuPG) 2.0.26 (Gpg4win 2.2.2)
libgcrypt 1.6.1
Copyright (C) 2013 Free Software Foundation, Inc.
...
```

Confirm the developer keys have been imported at the Git Shell prompt:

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

Confirm your settings file is present and contains the correct login information:

**D:\Users\username\.m2\settings.xml**

```
<settings>
  <servers>
    <server>
      <id>ossrh</id>
      <username>sonatypeusername</username>
      <password>sonatypepassword</password>
    </server>
  </servers>
</settings>
```


## Publishing
At the git shell, cd into the project directory (workspace\application) and execute the following commands:

```
mvn clean deploy
mvn release:clean release:prepare
mvn release:perform
```

This will publish the artifact, solidify the release tag, and increment the snapshot number. Be sure to recommit the new snapshot to git afterwards.