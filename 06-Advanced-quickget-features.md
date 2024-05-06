# Command-line arguments

Here are the command line arguments for `quickget`.

```text
Usage:
  quickget <os> <release> [edition]
  quickget ubuntu 22.04

Advanced usage:
  quickget <arg> [path] <os> [re] [ed]
  quickget --download ubuntu 22.04

Arguments:
  -[12345]              <os>           : Show info* about OS
  --download       (-d) <os> <re> [ed] : Download image; no VM configuration
  --create-config (-cc) <os> [path/url]: Create default VM config for image
  --open-homepage  (-o) <os>           : Open homepage for the OS
  --version        (-v)                : Show version
  --help           (-h)                : Show this help message
-------------------------- For testing & development ---------------------------
  --url            (-u) [os] [re] [ed] : Show image URL(s)
  --check          (-c) [os] [re] [ed] : Check image URL(s)
  --list           (-l)                : List all supported systems
  --list-csv      (-lc)                : List everything in csv format
  --list-json     (-lj)                : List everything in json format
--------------------------------------------------------------------------------
 *info: 1=Logo 2=Based of 3=Credentials 4=Homepage 5=Short info
        Can be used in any combination like -13254 or -52
```

# Adding a new OS to quickget

Here's the quick 'n dirty guide to adding a new OS to `quickget`

 1. Update `os_support()` - add new OS, all lowercase
 2. Update `os_info()` - Fill all possible fields for the new OS: Here's an example:

```shell
    <OS name>)     INFO="<OS nice name>|<OS based on>|<OS default login:pass if any>|<OS homepage>|<ABOUT>";;
```

 3. Create a `releases_newos()` generator (required) outputs the current supported release versions, starting with the newest.
 4. Create a `editions_newos()` generator (optional) outputs the editions if new OS has multiple flavours/editions
 5. Update `make_vm_config()` - add any *required* new OS tweaks
 6. Create a `get_newos()` function - This echoes the URL to the ISO and HASH. See the other existing functions for reference, but here's an simple example.

```shell
function get_newos() {
    local HASH=""
    local ISO=""
    local URL=""
    
    ISO="newos-${RELEASE}-${EDITION}-amd64.iso"
    URL="https://www.newos.org/download/${RELEASE}/${EDITION}"
    HASH=$(web_pipe "${URL}/SHA512SUMS" | grep "${ISO}" | cut_1)
    echo "${URL}/${ISO} ${HASH}"
}
```