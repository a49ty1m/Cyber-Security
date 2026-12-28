# [Project] Bandit Level 8 → Level 9 — Notes
**Date:** 2026-10-24  
**Target:** OverTheWire Bandit (Level 8 → Level 9)  
**Author:** Aditya Mishra

## Tools & methodology
Tools:   ls, file, wc, sort, uniq
Method:  hint eas given that the line is unique so i sorted the file and found the unique line with sort and uniq command 

## Commands used
```bash
ls
file data.txt
wc -l data.txt
sort -u data.txt #worong line of command i used 
sort data.txt | uniq -u
```

## Findings / Solution
- Password for next level:EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl

## Execution
```bash
❯ ssh bandit8@bandit.labs.overthewire.org -p 2220
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit8@bandit.labs.overthewire.org's password:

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

bandit8@bandit:~$ ls
data.txt
bandit8@bandit:~$ file data.txt
data.txt: ASCII text
bandit8@bandit:~$ wc -l data.txt
1001 data.txt
bandit8@bandit:~$ sort -u data.txt
0MkFAj3o3pUsbzhIwWfMU2oBDXtApYdr
0n5IXWEo6LfYpoXKvPj6Sw9VNc8LqurC
0orDDXiYE5a7AwymM3ZSUBOX762OfvW2
12D8OH8V9CnJ6QL2GPlin7ssgRoZlbC2
1cYphPyk110S8fxgx71UaSHfAXNU1FHJ
2WBYJrH9ZKB1jtI8hvlouocMYS2J5vnk
2WtK9MNeEUabPGuADWUnkROnUBAYpkbb
34gxV3lNTkh2AO07eRo3kMJVDCXIZln1
3bqOCCQlAnF6SBRzqy3gKnHxUrcBWQt1
46CydyWIq4tPNdD7satrgnWMFwgn5wYh
58tbCqy1yHxqlOl2fB36JjjC7kaLhUtK
5dv5nvUWz2eoVXCwaC3BsNXlGLuXWmmI
6mVlFkotHMXKGYP0xHV6SFtku7rS6AR8
6qmNpKmsIkKTRIuqXlrLhOB3wlguLSCZ
7j0E0EnLpjmKdyfwtlektvxq5kuIDqDZ
9rdZx6X47bL6LbVF72EL2V64BpZZTK86
AVmYZulIio8Ple763HQaGEMzniIuscpd
b5a8ttpOCG7d3wmVkrVhRfN3O5wMB9HR
BCqLvkMbMab1WQD1woyohkYoLKSz3d1v
bktDkL6YlgfZxh4eIyNmCFmGkUSqyCJM
bn8dhG0HHpCwOGNZvKOloW7v4GoyVUI0
bPQAuyitBSAHP2ajR2uFusFc6kDdZ2qv
c4HK2ihqhArZ2Pq9VuZrgvMAwtnY8bmC
D5JUkKAkEoFu8pJXRwUJQYjh0gFrxlJQ
d63eC7PeVScmXYEMB2gtruwYJltrGwqT
dMfVdtaVOH0fvZXUo2uX1QGcHrvFMgZS
edr9K8au06nMnjL1CeFK2YlOtUQPYzM0
EfOP9Vzuqa23PBHjVGiCQr8Vv5UEDSDk
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
enCUs4ZiUH4W7brNI5utKBNlNCQ0LwS7
eQVwZxT3UtFPXXSxGJ0aDUGrnqpoVZwB
eYmWrk7jRIirhnfebVZIhrsyFtYG5zVn
F01yZdl1MTgTGohoqOMR0RnWMvJFHg4E
FZO6fdpnpn2n7PKMgPWU4SNZ8bwumJ7w
g2DVFIgsxRtck9knSZaflpfJyAjKLidO
G7pPgMYPYBknt9nK38uBd7uk01qZISYp
GAtl6bOP3rS6XZLTerWq7wTeZn5CfcQm
GD9vJQc1CRQlHqOSCkTKv9qwuQdp40GN
GMK41nb7vchtnC7DvXviwricdPoqhXom
gSTnR6Qku1Xb6euC2GcXaYGBk9P78b0Q
HkQwcioUPGpm0WyRiVYD4m8SrebMWRsF
hWrm3RXLPpl8QOeh2fPXLzQyCK5RE6CM
I93zpNPXDvDDo6ZdKgSgYoZ9JbIPCKrn
iKqk0M3fkuCVV8O1v0XeeBoLheXGaHJJ
J1VIFEPFLP1LQgBujrN8XMxaycoKip9K
JnKG5ssggPr2IiF0Va4OjBtkUWXmr7sZ
KmYzsHV3chAt6HFN718xMC0ctSMb8WYt
KOFtSFw7OYQIXQ3j7aIcDwIVzJACwhXO
KSBwLhd4rqPVBHKf6k7Bo0gYfoQpvIVW
L8jyJuN1sYtas0WLMAIyiWKs9UD0iJGZ
LF5tk7ojfXY2gp2t3S8ueV5sCyZHjRh0
Mv7uquLXslERWb1ksLeg9LDBYCDYfAPt
nitpm2KhAFTHs12PMpoq5R82R6HQOML8
njEHfa3T7NFgpfTMf2SrtNH0cjnVxKGZ
NvKniZJxttTLrNiXfHuX8UIAeADypkT2
O1KKD8O2XBUpVdGQwyfY1qMNEX3sP1W8
oGkk7DTDRb2PhBxyX1bAV7umcMhJP4Qv
oPqw2YKs49qTh0HJZhmDqCiQiX8YQjwQ
P31y19XZbWIefjSU1Vr9OrykC2sqbv8h
pO3o7gyGjJH3L7qxkjTXmaKrQrtwIEMO
pP0GhsUf5JJ7awCwAt3vchjuSKK505xj
qX94exGy8o0EWqJeViZY3b6TuJKn8nxA
QxHkAfKQN3PtGhkrRZqjfhhZfg5TCSXn
rAVpoBUpUIcrDRhQoYuHs1oc81pFYNPr
RoRsn43IKuqgzsEarF3XsagLQR7CrkrR
rPsg3QFojlRlcBCOwkBVb5uqYHmMUNYm
sGnoRpQPqcVpFphSKl8QK7PAAWRl75xc
SI1JfrQ1rKHwWR5FZVRACn35s54K27CX
spJnytanD0uw0sY1AGxASsgZ7sEs2Zvx
spSOztVUZvXJHam4nIAiLDprGVXINX7I
SQTlGNpqWtdgKDkv5OH0RGpeeV3uygOh
stildPyT5Qkp1K8VwmY1eI2xw0fW86Il
SvHvxXMnfIPPNA6Yr00F6JbGTMIyJfws
sY7gEvGWcmF7Rfz5KC5vD5OhLTXhp9tm
te0jTF5yjPEyznuYGTNwfyAvdnl1f3n6
TEPYg301I3u2MkpGA20hCEWZ4RFDQKYa
th36qYoJDOLJQPew1NqBFVdIblVTN68b
tJgYRIeTY19xK5kCelPzOIpMC0lmust1
tr7PxLLQUSqo2jGmKMeeNzePmRuRQ1tP
tS71BRsb9Aa8wjGgYmPkPe6BnUOBiFuv
txBfz1hIfVg7LM4V2vOgZS49ZuAJBg0K
U6NUyhKin1QPvVOxhCD9fDRJ9CBbn2OP
uo1iZ6F8ZunkBJuvHXDGXhtuQRFUs1eD
uR1rfmg9h0McD5cMjSaG4215yDmndCDT
v3GsHWsL2qsWDfVeb1Pd9RCTdtmkSNG1
vhPaNtAbGVneyporAldPLdsLqjb9LG2B
VsedRW1fAWJqEvUtmu82IrmWRcv7NrZw
w9ZPt7eomtpupkoDEO92GlJ92PSwmYLk
WAFcymZkLScqCGW3UygVgYEBK7PPm5BU
wAnwVnMnDTDUJkgXyZVAEvsyexjRiFEL
wdBRHbo7jBndy1ou7ZMcK4u8EIjbS22a
xE5QJUNwWQnY4mXOjKjO8TCTNLR0oqt4
xQkYqaZupJIpvaQ2FlDuyPVKqiLeUTiE
XuLEF98boNFcawz35FwFnP7kAENhvPLx
YBumMQZOY8H5RbDxVSLbtJOcsFsPswm6
Yw1Wj8a41zQMewL97QUOV6aB8YzSyfIL
YYRM8FxoVgFjh3b2uGNhD82sXeGFmM4a
zLcTGHXgASIc1Rq7Pp8KayszoFY5svHT
zQJWY847HnbbbjBb2UJjnN3TRUbgHWGi
zRwem8kZlvQxeVZNnxzWSKIJSLFmZVdG
zyuIZftDYqk1XnAOUaCizt9zpVCvy4fW
bandit8@bandit:~$ sort data.txt | uniq -u
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
bandit8@bandit:~$
```
