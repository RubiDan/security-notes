# simple

- **Source:** [PortSwigger](https://portswigger.net/web-security/file-path-traversal/lab-simple)
- **Level:** Apprentice
- **Vulnerability class:** Path traversal
- **Date:** 2026-12-01

## Goal
This lab contains a path traversal vulnerability in the display of product images. To solve the lab, retrieve the contents of the `/etc/passwd` file.

## What I tried
I right-clicked one of the product images and opened it in a new tab. The image is loaded from a URL like:

```
/image?filename=23.jpg
```

I changed the `filename` value to `../../etc/passwd` and got "No such file". I added one more `../` and tried `../../../etc/passwd`, which worked and solved the lab.

The images are probably stored in a folder like `/var/www/images/`, so going up three directories reaches the root `/`, and from there `etc/passwd`.

To see the file's contents, I intercepted the same request in Burp and sent it to Repeater. The response contained the `/etc/passwd` file, which lists the users on the server.

## Solution
```
/image?filename=../../../etc/passwd
```

## Root cause
The application takes the `filename` parameter and adds it to the images folder path without checking it.
Because `../` isn't blocked, the input can move out of that folder and read any file on the server.

## Fix
- Don't pass user input into file paths directly. Where possible, only accept values from a fixed list of allowed file names.
- If that's not possible, build the full path and check that it is still inside the images folder before opening the file.

## What I learned
What path traversal is, and how to use `../` to move out of the intended folder and read files like `/etc/passwd`.