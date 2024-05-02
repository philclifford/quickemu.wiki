# Command-line arguments

Here are the command line arguments for `quickget`.

```text
                           _              _
         __ _ _   _ _  ___║ ║ ____ _  ___║ ║_
        / _` ║ ║ ║ ║ ║/ __║ ║/ / _` ║/ _ \ __║
       ( (_║ ║ ║_║ ║ ║ (__║   < (_║ ║  __/ ║_      MIT
        \__, ║\__,_║_║\___║_║\ \__, ║\___║\__║   license
           ║_║  version: 4.9.3 ║___/ part of Quickemu project
--------------------------------------------------------------
         > Quickly create and run optimised Linux, <
       > Windows and macOS desktop virtual machines. <

 Project - https://github.com/quickemu-project/quickemu
 Discord - https://wimpysworld.io/discord
--------------------------------------------------------------

Basic Usage:
 quickget <os> <release> [edition]
 quickget ubuntu 22.04

Advanced Usage:
 quickget <arg> [path] <os> [re] [ed]
 quickget --download ubuntu 22.04

Arguments:
 -[12345]              <os>           : Show info* about OS
 --download       (-d) <os> <re> [ed] : Download the ISO only; no VM configuration
 --create-config (-cc) <os> [path/url]: Create default VM config for image
 --open-homepage  (-o) <os>           : Open homepage for the OS
 --version        (-v)                : Show version
 --help           (-h)                : Show this help message
-------------- For testing & development ---------------------
 --url            (-u) <os> <re> [ed] : Show download URL for an OS release/edition
 --url-all       (-ua) <os>           : Show all download URLs for an OS
 --check          (-c) <os> [re] [ed] : Check download an OS release/edition is available
 --check-all     (-ca) <os>           : Check all downloads for an OS are available
 --list           (-l)                : List all supported systems in plain text
 --list-csv      (-lc)                : List all supported systems in csv format
 --list-json     (-lj)                : List all supported systems in json format
--------------------------------------------------------------
   *info: 1=Logo 2=Based of 3=Credentials 4=Homepage 5=Short info
    Can be used in any combination like -13254 or -52
```
