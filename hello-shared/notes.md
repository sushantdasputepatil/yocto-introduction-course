### 1. Which NEEDED entry in hello records its dependency on your library?

**ANS ->** libmessage.so (listed as a NEEDED entry in the .dynamic section of hello).

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -d hello | grep NEEDED

0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

### 2. Where is print_message undefined, and where is it defined?

**ANS ->** print_message is undefined (UND) in hello (which calls it) and defined (T, in the .text code section) in libmessage.so (which implements it).

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -sW hello libmessage.so | grep print_message

    6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
   81: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    8: 00000000000005c4    32 FUNC    GLOBAL DEFAULT   11 print_message
   69: 00000000000005c4    32 FUNC    GLOBAL DEFAULT   11 print_message
```

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-nm -D hello | grep print_message

                U print_message
```

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-nm -D libmessage.so | grep print_message

00000000000005c4 T print_message
```

### 3. Which library supplies the C output routine used by message.c?

**ANS ->** libc.so.6 (the GNU C standard library, which supplies routines such as puts or printf).

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -d libmessage.so | grep NEEDED

0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

### 4. How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?

**ANS ->** To make `hello` find `libmessage.so` in the same directory without baking in an absolute host path (like `/home/sushant/hello-shared`), the executable is linked with `-Wl,-rpath,'$ORIGIN'`.

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -d hello | grep -E "RPATH|RUNPATH"

0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

### file commands output

```bash
sushant@sushant-pc:~/hello-shared$ file hello

hello: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=7b57247560e428a2be7a003f7ddc7cc0f18766bf, for GNU/Linux 3.2.0, with debug_info, not stripped
```

```bash
sushant@sushant-pc:~/hello-shared$ file libmessage.so

libmessage.so: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, BuildID[sha1]=3ed0fc4404d77fbccac5c13915830d02b087e56d, with debug_info, not stripped
```

### readelf commands output

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -d hello | grep NEEDED

0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -sW hello libmessage.so | grep print_message

    6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
   81: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    8: 00000000000005c4    32 FUNC    GLOBAL DEFAULT   11 print_message
   69: 00000000000005c4    32 FUNC    GLOBAL DEFAULT   11 print_message
```

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -d libmessage.so | grep NEEDED

0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

```bash
sushant@sushant-pc:~/hello-shared$ aarch64-linux-readelf -d hello | grep -E "RPATH|RUNPATH"

0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

### Toolchain used

- Bootlin stable toolchain for aarch64 with glibc - arch64--glibc--stable-2026.08-1
  - https://toolchains.bootlin.com/downloads/releases/toolchains/aarch64/tarballs/aarch64--glibc--stable-2026.08-1.tar.xz

### Build commands

- Download bootlin toolchain (aarch64+glibc) in Downloads directory and extract it there
- copy hello-shared directory to home directory and run following commands

1. `export PATH=$PWD/../Downloads/aarch64--glibc--stable-2026.08-1/bin:$PATH`
2. `cd ~/hello-shared`
3. `make`

### runtime loader choice

- I am using '$ORIGIN' which Tells the dynamic loader (ld-linux-aarch64.so.1) on the target machine to look in the exact directory where the hello executable lives and not your current working directory (.) and not a host path.

### Any problems solved

- NA
