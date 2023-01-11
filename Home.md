# Welcome

Welcome to the SHARK code wiki.

# Introduction

To use shark you first need to install the code with the command:

```
$ git clone https://ulebreui@bitbucket.org/ulebreui/shark.git
```

Go to the compilation folder:
```
cd shark/bin
```
Then you need to compile it:
```
Make
```

It's as simple as that. You now have an executable file. To use shark you need a namelist, there are some in the namelist folder. Once you have copied shark and the namelist (e.g. collapse.nml), you can copy both in your run folder and launch shark with the command:

```
./shark collapse.nml
```