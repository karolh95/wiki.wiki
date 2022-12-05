1. Create Root certificate

1.1 Create `root.cnf` file
```
[ req ]
default_bits       = 2048
default_md         = sha256
prompt             = no
encrypt_key        = no
distinguished_name = root_ca

[ root_ca ]
countryName            = ""
stateOrProvinceName    = ""
localityName           = ""
organizationName       = "Root"
organizationalUnitName = ""
commonName             = "Root"
emailAddress           = "root@root.com"
```
1.2 Sign Root Cert
```
openssl genrsa -des3 -out rootCA.key -passout pass:[password] 2048
openssl req -new -x509 -passin pass:[password] -key rootCA.key -out rootCA.pem -config root_ca.cnf -days 1024
```
download `rootCA.pem` and import as Trusted Root Certification Authorities in OS

2. Create new certificate, signed by Root Certificate

2.1 Create `domain.com.cnf` file for signed cert
```
[ req ]
prompt             = no
encrypt_key        = no
distinguished_name = domain_com

[ domain_com ]
countryName            = ""
stateOrProvinceName    = ""
localityName           = ""
organizationName       = "Domain"
organizationalUnitName = ""
commonName             = "Domain com"
emailAddress           = "example@domain.com"
```
2.2 Create `V3.ext`

```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = domain.com
DNS.2 = *.domain.com
```

2.3 Create and sign new certificate with Root Cert
```
openssl -new server.csr rsa:2048 local-key.pem domain.com.cnf x509 -req -passin pass:[password] -in server.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial -out local-cert.pem -days 500 -sha256 -extfile v3.ext
```

Create symlink to the `my-domain.com` cert

```
ln -s /home/[user]/domain.com.crt /usr/local/share/ca-certificates/domain.com.crt
```
Update certificates
```
sudo update-ca-certificates
```