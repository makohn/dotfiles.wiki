#### Table of Contents
1. [macOS](#macOS)
2. [Raspberry Pi](#RasPi)
3. [Unix/Linux](#Unix)
4. [CS-Approved](#CS-Approved)
5. [Netcat](#Netcat)

## macOS

### Recording a wav

`brew install sox` [https://stackoverflow.com/a/14758438](https://stackoverflow.com/a/14758438)<br></br>
`sox -d test.wav`  <br></br>

### Playing a wav

`afplay test.wav` [https://superuser.com/a/298203](https://superuser.com/a/298203)<br></br>

### Conver to sample rate

`sox file.wav -r 16000 newfile.wav`

### Getting dir size in readable format

`du -hs .` [https://superuser.com/a/402000](https://superuser.com/a/402000)

### Debugging a C/C++ Program with gdb/lldb
 
`gdb ./a.out`
[https://stackoverflow.com/a/2876374](https://stackoverflow.com/a/2876374)

### Show which dylib files have been used to execute a program

`otool -L /path/to/program`(https://apple.stackexchange.com/a/247229)
## RasPi

### Change keyboard layout

`setxkbmap de`

## Unix 

taken from: [YouTube](https://www.youtube.com/watch?v=Zuwa8zlfXSY)

### 1. redo last command but as root

`sudo !!`

### 2. open an editor to run a command

`ctrl+e+x`

### 3. create a super fast RAM disk (volatile)

`mkdir -p /mnt/ram` <br>
`mount -t tmpfs tmpfs /mnt/ram -o size=8192M` 

### 4. don't add command to history (note the **leading space**)

&nbsp;` ls -l`

### 5. fix a really long command in editor

`fc`

### 6. tunnel with ssh (local port 3337 -> remote host's 127.0.0.1 on port 6379)

`ssh -L 3337:127.0.0.1:6379 user@remotehost.com -N`

### 7. quickly create folders

`mkdir -p folder/{sub1, sub2}/{sub1, sub2, sub3}` <br>
`mkdir -p folder/{1..100}/{1..100}`

### 8. intercept stdout and log to file

`cat file | tee -a log | cat > /dev/null`

### 9. exit terminal but leave all processes running

`disown -a && exit`

### 10. find all (known) ip addresses in LAN

`arp -a`

## CS-Approved

### 1. recursively remove files found by `find`

`find . -name "*.txt" -exec rm -rf {} \;`

## Netcat

(taken from [Twitter](https://pbs.twimg.com/media/DrSjGFOU0AAK6eZ.jpg:large))

### start a server and listen on PORT

`nc -l PORT`

### be a client and open TCP/UDP connection to IP:PORT

`nc IP PORT`

### Send files (💖)

##### receiver:

`nc -l 8080 > file`

##### sender:

`cat file | nc RECEIVERS_IP 8080`

### Make HTTP requests

`printf 'GET / HTTP/1.1\nHost:example.com\r\n\r\n' | nc example.com 80`

## General

### Mirror website

`wget --mirror --convert-links --adjust-extension --page-requisites 
--no-parent http://example.org`

### Turn single line file into multiple lines

```bash
fold -100 -s file.txt > file_folded.txt
# -s : do not split words (wrap only on space)
# -100 : ca. 100 chars per line
```

### Split file into multiple files 

```bash
split -l 200000 file.txt --additional-suffix MYSUFFIX
# -l : the number of lines that the splitted files will have
# --additional-suffix : an additional suffix for the files
```