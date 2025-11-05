# SKILL_ASSESSMENT_2_MPMC


AIM:

 Write an assembly language program in 8051 to generate a 500 µs delay using Timer 0 in Mode 2 and toggle Port 1.3.

APPARATUS REQUIRED:

LAPTOP WITH KEIL SOFTWARE

PROGRAM:
```
ORG 0000H

START:  MOV TMOD, #02H      ; Timer0 in Mode2 (8-bit auto-reload)
        MOV TH0, #06H       ; Reload = 06H -> 256-06H = 250 ticks per overflow
        MOV TL0, #06H       ; initial TL
        CLR TF0             ; clear Timer0 overflow flag
        SETB TR0            ; start Timer0

MAIN:   MOV R5, #00         ; overflow counter = 0

WAIT1:  JNB TF0, WAIT1      ; wait until TF0 = 1 (overflow)
        CLR TF0             ; clear TF0
        INC R5

        CJNE R5, #02, WAIT1 ; need 2 overflows for 500 µs (2 * 250 = 500)
        MOV R5, #00

        CPL P1.3            ; toggle P1.3
        SJMP MAIN

        END
     
```
INPUT:
<img width="1918" height="1019" alt="Screenshot 2025-11-05 104123" src="https://github.com/user-attachments/assets/19b6c933-ba10-4590-9f10-2fac2cc057ff" />

OUTPUT:
<img width="1917" height="1018" alt="image" src="https://github.com/user-attachments/assets/b1caf879-a9c9-439f-811e-2bc561806a17" />

RESULT:

Thus an assembly language program in 8051 to generate a 500 µs delay using Timer 0 in Mode 2 and toggle Port 1.3.
