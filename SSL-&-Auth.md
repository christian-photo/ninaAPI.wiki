# SSL
Version 3 reintroduced ssl support, requiring a pfx certificate. Here is an example of how you can generate one yourself:
```cmd
mkcert -install
mkcert localhost 127.0.0.1 <other ips that you need the certificate to be valid for>
openssl pkcs12 -export -inkey <key>.pem -in <cert>.pem -out ssl-certificate.pfx
rm key.pem
rm cert.pem
```