# [Project] Bandit Level 9 → Level 10 — Notes
**Date:** 2026-10-24  
**Target:** OverTheWire Bandit (Level 9 → Level 10)  
**Author:** Aditya Mishra

## Tools & methodology
Tools:   ls, file, wc, sort, strings, grep
Method: used hint it mentioned The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.
So i used strings command to extract the human-readable strings and then grep command to filter the strings that are preceded by several ‘=’ characters.

## Commands used
```bash
ls
file data.txt
wc -l data.txt
sort data.txt | grep = -A 10 -B 10 # wrong coomand used 
strings data.txt | grep = -A 5 -B 5
```

## Findings / Solution
- Password for next level:B0s2khmbT9u0geKuOoVGW3JZKhndE3BG

## Execution
```bash
❯ ssh bandit9@bandit.labs.overthewire.org -p 2220
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit9@bandit.labs.overthewire.org's password:

      ,----..            ,----,          .---.
     /   /   \         ,/   .`|         /. ./|
    /   .     :      ,`   .'  :     .--'.  ' ;
   .   /   ;.  \   ;    ;     /    /__./ \ : |
  .   ;   /  ` ; .'___,/    ,' .--'.  '   \' .
  ;   |  ; \ ; | |    :     | /___/ \ |    ' '
  |   :  | ; | ' ;    |.';  ; ;   \  \;      :
  .   |  ' ' ' : `----'  |  |  \   ;  `      |
  '   ;  \; /  |     '   :  ;   .   \    .\  ;
   \   \  ',  /      |   |  '    \   \   ' \ |
    ;   :    /       '   :  |     :   '  |--"
     \   \ .'        ;   |.'       \   \ ;
  www. `---` ver     '---' he       '---" ire.org


Welcome to OverTheWire!

If you find any problems, please report them to the #wargames channel on
discord or IRC.

--[ Playing the games ]--

  This machine might hold several wargames.
  If you are playing "somegame", then:

    * USERNAMES are somegame0, somegame1, ...
    * Most LEVELS are stored in /somegame/.
    * PASSWORDS for each level are stored in /etc/somegame_pass/.

  Write-access to homedirectories is disabled. It is advised to create a
  working directory with a hard-to-guess name in /tmp/.  You can use the
  command "mktemp -d" in order to generate a random and hard to guess
  directory in /tmp/.  Read-access to both /tmp/ is disabled and to /proc
  restricted so that users cannot snoop on eachother. Files and directories
  with easily guessable or short names will be periodically deleted! The /tmp
  directory is regularly wiped.
  Please play nice:

    * don't leave orphan processes running
    * don't leave exploit-files laying around
    * don't annoy other players
    * don't post passwords or spoilers
    * again, DONT POST SPOILERS!
      This includes writeups of your solution on your blog or website!

--[ Tips ]--

  This machine has a 64bit processor and many security-features enabled
  by default, although ASLR has been switched off.  The following
  compiler flags might be interesting:

    -m32                    compile for 32bit
    -fno-stack-protector    disable ProPolice
    -Wl,-z,norelro          disable relro

  In addition, the execstack tool can be used to flag the stack as
  executable on ELF binaries.

  Finally, network-access is limited for most levels by a local
  firewall.

--[ Tools ]--

 For your convenience we have installed a few useful tools which you can find
 in the following locations:

    * gef (https://github.com/hugsy/gef) in /opt/gef/
    * pwndbg (https://github.com/pwndbg/pwndbg) in /opt/pwndbg/
    * gdbinit (https://github.com/gdbinit/Gdbinit) in /opt/gdbinit/
    * pwntools (https://github.com/Gallopsled/pwntools)
    * radare2 (http://www.radare.org/)

--[ More information ]--

  For more information regarding individual wargames, visit
  http://www.overthewire.org/wargames/

  For support, questions or comments, contact us on discord or IRC.

  Enjoy your stay!

bandit9@bandit:~$ ls
data.txt
bandit9@bandit:~$ file data.txt
data.txt: data
bandit9@bandit:~$ wc -l data.txt
71 data.txt
bandit9@bandit:~$ sort data.txt | grep = -A 10 -B 10
grep: (standard input): binary file matches
bandit9@bandit:~$ strings data.txt | grep = -A 5 -B 5
vLqjp
c]8{
[@fhq-
C(z?U
HKp:D
`=Sc
}7;========== the
$3/y
>RYV
r:+YS
l|-n
G,rD%_
--
s0q6;
<rOz
cG}RK&
b_cZ
)oO#5
-c=,
\(\(
=9lj
1R7h
pI9d
Xzmb!
CexJ]
6-JycW
--
@ j,~
%1o-
X(Mt
&+E
1d^]6-
========== password
(4K3
ZKbg}z$
0;nQ!
-%N8
9K]|
--
$B33iH
(!#.
/7c~F
%HjS
R8m}w
Oj(%qy=
)PcYa
        /rG%
========== is
'vHS8,
N,qOK
Wn4y
J[f]"
x KA
--
^j^j
>.d+
%)q-1
9u!Dw(
dNLgc
S=/D
=av|
V`Y6DCT,@
+@n@
0=6%J3^7
GdYz;*
|ZV     1
p/I|E
t_qS
v#}n
--
%gSES
'/P3:
bD8sp
@X6m
^BPv
ab={
8R&L
.xo}
(,l#
hdqo
`O>X4
yR9Y/
c}.s
B=e"
W:;Jo
|5Z*
f(ac
4nAM
+3d .|
--
{xl+N
        'RSd
]?a"
X_7^
:'RO
Fy=W
`.KdIX
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
LjFCj
X|&O
yS@1Q
v}|S
A8Z#f
ctx#H
8{=9
g^U2
O]'/
P\Y~
81xH
fw~z
--
_&LC
"0Pf
,9{$
CnX|
DHxq!\
9"=>-"
J='h
T1h,wxu
f5s<
O+b)
f}L|
,KaI
bandit9@bandit:~$
```
