* https://stackoverflow.com/questions/22054578/how-to-run-a-program-without-an-operating-system
* https://github.com/cirosantilli/x86-bare-metal-examples

```
printf '\364%509s\125\252' > main.img
sudo apt-get install qemu-system-x86
qemu-system-x86_64 -hda main.img
```