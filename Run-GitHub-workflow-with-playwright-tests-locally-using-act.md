### Install act

https://github.com/nektos/act#installation

### Use original GitHub Runner (18GB) instead of the trimmed-down shipped one
```shell script
pull nektos/act-environments-ubuntu:18.04
act -P ubuntu-18.04=nektos/act-environments-ubuntu:18.04
```
