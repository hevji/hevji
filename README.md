```asm
section .data
s db "hi im hevji",10
l equ $-s

section .text
global _start
_start:
mov rax,1
mov rdi,1
mov rsi,s
mov rdx,l
syscall
mov rax,60
mov rdi,0
syscall
```
