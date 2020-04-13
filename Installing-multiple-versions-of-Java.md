When installing Java 11 from Homebrew, I get:
```
$ brew install java11
==> Downloading https://homebrew.bintray.com/bottles/openjdk@11-11.0.6+10.catalina.bottle.tar.gz
==> Downloading from https://akamai.bintray.com/98/985e0fc09118eeabd6d4542c7dd129baaebf240b1ee71d00f0617e8aa1d97cca?__g
######################################################################## 100.0%
==> Pouring openjdk@11-11.0.6+10.catalina.bottle.tar.gz
==> Caveats
For the system Java wrappers to find this JDK, symlink it with
  sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk

openjdk@11 is keg-only, which means it was not symlinked into /usr/local,
because this is an alternate version of another formula.

If you need to have openjdk@11 first in your PATH run:
  echo 'export PATH="/usr/local/opt/openjdk@11/bin:$PATH"' >> ~/.bash_profile

For compilers to find openjdk@11 you may need to set:
  export CPPFLAGS="-I/usr/local/opt/openjdk@11/include"

==> Summary
🍺  /usr/local/Cellar/openjdk@11/11.0.6+10: 651 files, 295MB
```

and then the command from [these instructions](https://medium.com/@brunofrascino/working-with-multiple-java-versions-in-macos-9a9c4f15615a) can't find it:

```
$ /usr/libexec/java_home -V
Matching Java Virtual Machines (1):
    14, x86_64: "Java SE 14"    /Library/Java/JavaVirtualMachines/jdk-14.jdk/Contents/Home

/Library/Java/JavaVirtualMachines/jdk-14.jdk/Contents/Home
```

**Update**: I wound up doing `ls /usr/local/opt/openjdk\@11/bin | while read s ; do ln -sfn /usr/local/opt/openjdk\@11/bin/${s} /usr/local/bin/${s} ; done`. I'm basically opting to switch out my local Java version by symlinking from `/usr/local/bin`, instead of changing the PATH. I want the PATH to be consistent on all hosts using the config files from this repo.