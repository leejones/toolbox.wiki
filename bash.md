## Debug a script

Prints out the commands as they run. Is helpful for finding the line where the scripts errors or slows down etc:

```
bash -x <your script>
```

You can also add `-v` for more verbose output.

## Generate a random password

```
openssl rand -base64 14 | shasum | cut -d ' ' -f 1
```