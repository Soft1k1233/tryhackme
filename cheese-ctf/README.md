# Cheese CTF — TryHackMe

**Room:** [Cheese CTF](https://tryhackme.com/room/cheesectfv10)  
**Difficulty:** Easy  
**Status:** Done  
**Date:** 2026-12-18  
**Target:** `10.112.184.162`  
**Attacker tun0:** `192.168.132.73`

---

## Summary

Full chain: **SQLi auth bypass → LFI → PHP Filter Chain RCE → SSH via writable `authorized_keys` → systemd timer + SUID `xxd` → root**.

---

## 1. Enumeration

- Target: `http://10.112.184.162/login.php`
- Web server: Apache 2.4.41
- OS: Linux Ubuntu 19.10/20.04/20.10
- DBMS: MySQL >= 5.0.12 (MariaDB fork)

---

## 2. SQL Injection — Auth Bypass

`login.php` filters the word `OR`, but `||` is not filtered.

```http
POST /login.php
username=admin'||'1'='1&password=x# Cheese CTF — TryHackMe

**Room:** [Cheese CTF](https://tryhackme.com/room/cheesectfv10)  
**Difficulty:** Easy  
**Status:** Done  
**Date:** 2026-12-18  
**Target:** `10.112.184.162`  
**Attacker tun0:** `192.168.132.73`

---

## Summary

Full chain: **SQLi auth bypass → LFI → PHP Filter Chain RCE → SSH via writable `authorized_keys` → systemd timer + SUID `xxd` → root**.

---

## 1. Enumeration

- Target: `http://10.112.184.162/login.php`
- Web server: Apache 2.4.41
- OS: Linux Ubuntu 19.10/20.04/20.10
- DBMS: MySQL >= 5.0.12 (MariaDB fork)

---

## 2. SQL Injection — Auth Bypass

`login.php` filters the word `OR`, but `||` is not filtered.

```http
POST /login.php
username=admin'||'1'='1&password=x
