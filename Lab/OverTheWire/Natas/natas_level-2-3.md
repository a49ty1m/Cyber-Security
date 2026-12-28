---
title: Natas Level 2 → Level 3
date: 2026-10-24
author: Aditya Mishra
difficulty: beginner
tags: [web, overthewire, natas]
---

# Natas Level 2 → Level 3

| Field      | Value                                    |
|------------|------------------------------------------|
| URL        | http://natas2.natas.labs.overthewire.org |
| Username   | natas2                                   |
| Password   | vsDOxoXyq3wckCP1ZmTZ71ngIA606odB         |

## Steps
1. opened firefox and entered url and it asked for username password
2. entered username and password and i was logged in
3. ented and tried to go to the source code but there was nothing there but a file line with <img src="files/pixel.png">
4. i accessed it and then thought to check if i can find something else that could help in the files folder 
5. there was a file in the folders with the name user.txt and there was the password inside it with content 
`# username:password
alice:BYNdCesZqW
bob:jw2ueICLvT
charlie:G5vCxkVV3m
natas3:K30JrSRHzjxq3paUQuwozY4MNvmNFyhI
eve:zo4mJWyNj2
mallory:9urtcpzBmH`

## Key Concepts
- directory traversal - just basic that we can read by going a step back sometimes using urls

## Flag / Password
```
natas3: K30JrSRHzjxq3paUQuwozY4MNvmNFyhI
```
