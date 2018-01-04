## Generate a random password

```
openssl rand -base64 14 | shasum | cut -d ' ' -f 1
```