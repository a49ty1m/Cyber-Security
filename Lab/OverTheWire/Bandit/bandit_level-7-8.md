# [Project] Bandit Level 7 → Level 8 — Notes
**Date:** 2026-10-24  
**Target:** OverTheWire Bandit (Level 7 → Level 8)  
**Author:** Aditya Mishra

## Tools & methodology
Tools:   ls, cat, file, grep
Method: hint was given that the key is next to the word `millionth` so i used cat along with grep to find the key. using -A 5 and -B 5 to get 5 lines before and after the word `millionth`.

## Commands used
```bash
ls
cat data.txt
file data.txt
cat data.txt | grep -i millionth -A 5 -B 5
```

## Findings / Solution
- Password for next level: VR1ljMayciFxbnUokuQmJFw6QC9VKtub

## Execution
```bash
❯ ssh bandit7@bandit.labs.overthewire.org -p 2220
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit7@bandit.labs.overthewire.org's password:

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

bandit7@bandit:~$ ls
data.txt
bandit7@bandit:~$ file data.txt
data.txt: Unicode text, UTF-8 text
bandit7@bandit:~$ cat data.txt | grep -i millionth -A 5 -B 5
ovum's  OinFoSNOVhMsnbaBY0amAfT2nQW3ihhP
thorium's       nWe6fssmN5IdoVrykEXCoNwHZ54oo0go
jumpier HW9Lia80UFI1nUg3PzkV4zQvEuI5FwIk
deducing        98Ym2x07xKkZQs3JQjNFtlzkX0z09jbD
skullcaps       ix2ZhLjnh8cpgygTb95P26rr5Vygst5O
millionth       VR1ljMayciFxbnUokuQmJFw6QC9VKtub
Anita's S0vXolYxUYu6RGJk8jfCsq4MSuEueBD2
huskiest        6F0LLOrJKAxEXjZ5UTmxMQsPJ4nMAVUf
roundhouse      pDuqWY4j86INc6j9NtVMx6krgtvLXZaL
pastimes        8GN3HtUunZQqp98ymgLyErt9t0rp5Kb6
carpus  Ro5hQtUPS3dK5vgdHw8AGZPTZYQgfiu9
bandit7@bandit:~$
```
