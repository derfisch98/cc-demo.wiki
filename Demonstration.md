# Reading the VMs Memory

> In this section, we will write a value to the VMs memory and then attempt to read that value from the hypervisor.

> Write a small program on the VM

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    volatile char *secret = "FLAG{VeryImportantSecretData}";
    printf("Program running at PID %d\n", getpid());
    scanf("%d");
    return 0;
}
```

> run the program, then on the hypervisor, dump the VMs memory into a file

```bash
# gcore -o memdump <qemu pid>
```

> search the dump for the flag

```bash
$ grep -a "FLAG{VeryImportantSecretData}" memdump.<qemu pid>
```