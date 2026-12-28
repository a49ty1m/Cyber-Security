---
title: Natas Level 3 → Level 4
date: 2026-10-24
author: Aditya Mishra
difficulty: beginner
tags: [web, overthewire, natas]
---

# Natas Level 3 → Level 4

| Field      | Value                                    |
|------------|------------------------------------------|
| URL        | http://natas3.natas.labs.overthewire.org |
| Username   | natas3                                   |
| Password   | K30JrSRHzjxq3paUQuwozY4MNvmNFyhI         |

## Steps
1. opened firefox and entered url and it asked for username password
2. entered username and password and i was logged in
3. ented and tried to go to the source code it showed even google can't find it, it means that the robots.txt is present containing the secret location
4. i accessed the robots.txt and there was a folder directory name /s3cr3t/
5. i accessed the /s3cr3t/ folder and there was a file name user .txt with a line natas4:JDrPnuZAKyl6MkiqQGFIddrqpvgOASth

## Key Concepts
- that for keeping sensitive files apart from search engines crawlers we use robots.txt to make them unindexed and inaccessible
- robots.txt its just a file contating what is allowed and disallowed for search engine crawlers to crawl
- for accessing hidden files we need to check robots.txt

## Flag / Password
```
natas4: JDrPnuZAKyl6MkiqQGFIddrqpvgOASth
```
