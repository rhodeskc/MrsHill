# Grep tips

## Two greps, single call

```sh
grep -e "expr1" -e "expr2" filename

grep -E "expr1|expr2" filename

grep "expr1\|expr2" filename
```

Similar to `sed -e "expr1; expr2"`

## Only Files

Only show files matching string, not results

- `-l` Shows filename
- `-r` Recurses directories

```sh
grep -l "<search terms>"
```

Example of doing an operation on each file

```sh
STRING_TO_SEARCH="^Example"
my_func() {
    vi $1
}

# FILESTOLOOKAT=$(find . -iname "*md" -exec grep -l "${STRING_TO_SEARCH}" {} \;)
FILESTOLOOKAT=$(grep -rl "${STRING_TO_SEARCH}" *md) 
for i in ${FILESTOLOOKAT} ; do my_func $i; done
```

## Line number and matching file

- `-H` is file
- `-n` is line

```sh
grep -Hn "<search terms>"
```

## Grep one file for lines not in another file

- `-v` - Invert match - remove this if you want to find matching lines
- `-x` - Match must match full line.
- `-F` - Fixed strings. Don't interpret the line as regex, treat it as a literal string.
- `-f FILE` - Must be last. 

For example, I have a list of episode hashes I

```
# Grab all the "filename [hashes].ext" hashes and put them in seen.txt
find . -type f 2>/dev/null | sed -nE 's/.*\[([^][/]+)\]\.[[:alnum:]]*$/\1/p' | sort | uniq > seen.txt

# Search my download file for any hashes that I've seen before
grep -vxFf seen.txt dl.txt
```

