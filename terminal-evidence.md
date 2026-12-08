Script started on 2026-12-08 02:44:05+00:00 [TERM="xterm" TTY="/dev/pts/1" COLUMNS="116" LINES="47"]
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mcat evidence/http.txt[27mcat evidence/http.txt
[?2004lGET /portal HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 200 OK
Content-Type: text/html

POST /login HTTP/1.1
Host: portal.example.invalid

HTTP/1.1 302 Found
Location: /portal/w7b2q6f4
Set-Cookie: MHS_W7B2=2215d52fceeeb2d58ba05295; Secure; HttpOnly
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mcat evidence/access.log[27mcat evidence/access.log
[?2004l732229 192.0.2.136 GET /appointments?last_name=%27%20UNION%20SELECT%20NULL%2C1354%2CNULL%20-- HTTP/1.1
505007 192.0.2.219 GET /appointments?last_name=%27%20OR%20%271%27%3D%271 HTTP/1.1
754648 192.0.2.148 GET /appointments?last_name=Jones%27%20-- HTTP/1.1
790933 192.0.2.96 GET /appointments?last_name=Smith HTTP/1.1
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7m~/saved_files/MHS-F26-W7B2Q6F4[27m~/saved_files/MHS-F26-W7B2Q6F4
[?2004lbash: /home/user/saved_files/MHS-F26-W7B2Q6F4: Is a directory
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mfile evidence/monitor.elf[27mfile evidence/monitor.elf
[?2004levidence/monitor.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=57937fb5c55e9d4f01e24bc587db7a6d6afacf26, for GNU/Linux 3.2.0, not stripped
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mreadelf -h evidence/monitor.elf[27mreadelf -h evidence/monitor.elf
[?2004lELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mstrings evidence/monitor.elf[27mstrings evidence/monitor.elf
[?2004l&/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
PTE1
MHS-BIN-2b6bf8071db63c73
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_end
_dl_relocate_static_pie
__bss_start
main
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mstrings evidence/monitor.elf[27mstrings evidence/monitor.elf
[?2004l&/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
PTE1
MHS-BIN-2b6bf8071db63c73
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_end
_dl_relocate_static_pie
__bss_start
main
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [?2004ltimed out waiting for input: auto-logout

Script done on 2026-12-08 03:13:49+00:00 [COMMAND_EXIT_CODE="0"]
Script started on 2026-12-08 03:50:08+00:00 [TERM="xterm" TTY="/dev/pts/0" COLUMNS="116" LINES="47"]
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mecho "Recording test"[27mecho "Recording test"' 
[?2004lRecording test
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mtail -n 10 terminal-evidence.md[27mtail -n 10 terminal-evidence.md
[?2004l.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [?2004ltimed out waiting for input: auto-logout

Script done on 2026-12-08 03:13:49+00:00 [COMMAND_EXIT_CODE="0"]
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mscript -a -q terminal-evidence.md[27mscript -a -q terminal-evidence.md
[?2004l[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mecho "NEW RECORDING SESSION"[27mecho "NEW RECORDING SESSION"
[?2004lNEW RECORDING SESSION
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mreadelf -h evidence/monitor.elf[27mreadelf -h evidence/monitor.elf
[?2004lELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mstrings evidence/monitor.elf[27m
[7msha256sum evidence/monitor.elf[27m[Aed_files/MHS-F26-W7B2Q6F4$ strings evidence/monitor.elf
sha256sum evidence/monitor.elf
[?2004l&/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
PTE1
MHS-BIN-2b6bf8071db63c73
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_end
_dl_relocate_static_pie
__bss_start
main
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment
bc1bbfca0ec33fb7909594b771afbef1d84964c325af29c7ba2f9d25b573b9f9  evidence/monitor.elf
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mcat evidence/memory-layout.txt[27m
[7mcat evidence/memory.hex[27m[Al:~/savedScript started on 2026-12-08 03:51:20+00:00 [TERM="xterm" TTY="/dev/pts/1" COLUMNS="116" LINES="47"]
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mecho "NEW RECORDING SESSION"[27mecho "NEW RECORDING SESSION"
[?2004lNEW RECORDING SESSION
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mreadelf -h evidence/monitor.elf[27mreadelf -h evidence/monitor.elf
[?2004lELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x401020
  Start of program headers:          64 (bytes into file)
  Start of section headers:          13832 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         28
  Section header string table index: 27
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mstrings evidence/monitor.elf[27m
[7msha256sum evidence/monitor.elf[27m[Aed_files/MHS-F26-W7B2Q6F4$ strings evidence/monitor.elf
sha256sum evidence/monitor.elf
[?2004l&/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
PTE1
MHS-BIN-2b6bf8071db63c73
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_end
_dl_relocate_static_pie
__bss_start
main
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment
bc1bbfca0ec33fb7909594b771afbef1d84964c325af29c7ba2f9d25b573b9f9  evidence/monitor.elf
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mcat evidence/memory-layout.txt[27m
[7mcat evidence/memory.hex[27m[Al:~/saved_files/MHS-F26-W7B2Q6F4$ cat evidence/memory-layout.txt
cat evidence/memory.hex
[?2004lBuffer starts at offset 0, capacity 48 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.
90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 42 42 42 42 10 96 3f 1c 39 64 39 65 32 36 36 61
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mstrings evidence/pharma.elf[27m
[7msha256sum evidence/pharma.elf[27m
[7mecho 'TUhTLVJFVi0zOTkxZWQyNmQ2NDllZTdj' | base64 -d[27m[A[AQ6F4$ strings evidence/pharma.elf
sha256sum evidence/pharma.elf
echo 'TUhTLVJFVi0zOTkxZWQyNmQ2NDllZTdj' | base64 -d
[?2004lka/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
PTE1
https://node-w7b2q6f4.example.invalid/update
/tmp/.w7b2q6f4.pid
ENC:TUhTLVJFVi0zOTkxZWQyNmQ2NDllZTdj
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_end
_dl_relocate_static_pie
__bss_start
main
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment
c2e0aff130dafbc312bbba8783d0ed17e4f396d9a6eb6ebe2e1d7ebb75c126fd  evidence/pharma.elf
MHS-REV-3991ed26d649ee7c[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mcat evidence/ledger-tip.txt[27m
[7mcat evidence/wallet_history.csv[27m
[7msha256sum evidence/wallet_history.csv[27m[A[As/MHS-F26-W7B2Q6F4$ cat evidence/ledger-tip.txt
cat evidence/wallet_history.csv
sha256sum evidence/wallet_history.csv
[?2004l900800
id,type,amount_sats,height,receipt_ref,fee_sats
RW7B21,receipt,82445,900790,,0
RW7B22,receipt,10384,900791,,0
RW7B23,receipt,20707,900792,,0
TW7B21,transfer,82060,900795,RW7B21,385
TW7B22,transfer,10184,900796,RW7B22,200
11faa731311e6c27662dec761484ecf9658539ef751b36d89efc655dacd960a2  evidence/wallet_history.csv
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mexit[27mexit
[?2004lexit

Script done on 2026-12-08 03:55:14+00:00 [COMMAND_EXIT_CODE="0"]
_files/MHS-F26-W7B2Q6F4$ cat evidence/memory-layout.txt
cat evidence/memory.hex
[?2004lBuffer starts at offset 0, capacity 48 bytes. Four saved frame bytes follow buffer. Next four bytes are saved return address, little endian. Remaining bytes are captured evidence. Do not execute bytes.
90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 41 42 42 42 42 10 96 3f 1c 39 64 39 65 32 36 36 61
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mstrings evidence/pharma.elf[27m
[7msha256sum evidence/pharma.elf[27m
[7mecho 'TUhTLVJFVi0zOTkxZWQyNmQ2NDllZTdj' | base64 -d[27m[A[AQ6F4$ strings evidence/pharma.elf
sha256sum evidence/pharma.elf
echo 'TUhTLVJFVi0zOTkxZWQyNmQ2NDllZTdj' | base64 -d
[?2004lka/lib64/ld-linux-x86-64.so.2
__libc_start_main
libc.so.6
GLIBC_2.34
__gmon_start__
PTE1
https://node-w7b2q6f4.example.invalid/update
/tmp/.w7b2q6f4.pid
ENC:TUhTLVJFVi0zOTkxZWQyNmQ2NDllZTdj
GCC: (Debian 14.2.0-19) 14.2.0
crt1.o
__abi_tag
crtstuff.c
deregister_tm_clones
__do_global_dtors_aux
completed.0
__do_global_dtors_aux_fini_array_entry
frame_dummy
__frame_dummy_init_array_entry
sample.c
__FRAME_END__
_DYNAMIC
__GNU_EH_FRAME_HDR
_GLOBAL_OFFSET_TABLE_
__libc_start_main@GLIBC_2.34
_edata
_fini
__data_start
__gmon_start__
__dso_handle
_IO_stdin_used
_end
_dl_relocate_static_pie
__bss_start
main
evidence
__TMC_END__
_init
.symtab
.strtab
.shstrtab
.note.gnu.property
.note.gnu.build-id
.interp
.gnu.hash
.dynsym
.dynstr
.gnu.version
.gnu.version_r
.rela.dyn
.init
.text
.fini
.rodata
.eh_frame_hdr
.eh_frame
.note.ABI-tag
.init_array
.fini_array
.dynamic
.got
.got.plt
.data
.bss
.comment
c2e0aff130dafbc312bbba8783d0ed17e4f396d9a6eb6ebe2e1d7ebb75c126fd  evidence/pharma.elf
MHS-REV-3991ed26d649ee7c[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mcat evidence/ledger-tip.txt[27m
[7mcat evidence/wallet_history.csv[27m
[7msha256sum evidence/wallet_history.csv[27m[A[As/MHS-F26-W7B2Q6F4$ cat evidence/ledger-tip.txt
cat evidence/wallet_history.csv
sha256sum evidence/wallet_history.csv
[?2004l900800
id,type,amount_sats,height,receipt_ref,fee_sats
RW7B21,receipt,82445,900790,,0
RW7B22,receipt,10384,900791,,0
RW7B23,receipt,20707,900792,,0
TW7B21,transfer,82060,900795,RW7B21,385
TW7B22,transfer,10184,900796,RW7B22,200
11faa731311e6c27662dec761484ecf9658539ef751b36d89efc655dacd960a2  evidence/wallet_history.csv
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [K[7mexit[27mexit
[?2004lexit
[?2004h]0;nmpiana-academy@webshell: ~/saved_files/MHS-F26-W7B2Q6F4nmpiana-academy@webshell:~/saved_files/MHS-F26-W7B2Q6F4$ [7mcat > final-exam.md <<'EOF'[27m
[7m# Final exam[27m

[7mExam ID: MHS-F26-W7B2Q6F4[27m

[7m## 08 Web traffic[27m
[7m08.status: 302[27m
[7m08.cookie: MHS_W7B2[27m
[7m08.token: 2215d52fceeeb2d58ba05295[27m
[7m08.redirect: /portal/w7b2q6f4[27m
[7m08.missing: SameSite[27m

[7m## 09 SQL evidence[27m
[7m09.event: 732229[27m
[7m09.input: ' UNION SELECT NULL,1354,NULL --[27m
[7m09.source: 192.0.2.136[27m
[7m09.tautology: 505007[27m
[7m09.normal: 790933[27m

[7m## 10 Binary inspection[27m
[7m10.magic: 7f454c46[27m
[7m10.entry: 0x401020[27m
[7m10.machine: Advanced Micro Devices X86-64[27m
[7m10.marker: MHS-BIN-2b6bf8071db63c73[27m
[7m10.hash: bc1bbfca[27m

[7m## 11 Memory evidence[27m
[7m11.boundary: 48[27m
[7m11.return: 0x1c3f9610[27m
[7m11.nops: 21[27m
[7m11.outside: 16[27m
[7m11.marker: 9d9e266a[27m

[7m## 12 Reverse engineering[27m
[7m12.magic: 7f454c46[27m
[7m12.network: https://node-w7b2q6f4.example.invalid/update[27m
[7m12.path: /tmp/.w7b2q6f4.pid[27m
[7m12.deco