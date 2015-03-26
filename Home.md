### Generate Certificate Request
openssl req -new -sha256 -key doj.localhost.local.key -out doj.local.csr

**Verify CSR --listout certificate output**
openssl req -noout -text -in domain.com.csr

**Browse Cerificate**
openssl x509 -noout -text -in doj.local.crt

### Generate private key
openssl genrsa -out doj.localhost.local.key 4096

### Generate Certificate by CA signing CSR
openssl ca -keyfile private/ca.key -cert certs/ca.ews.usdoj.crt -extensions usr_cert -notext -md sha256 -in certs/doj.localhost.local.csr -out certs/doj.localhost.local.crt
openssl ca -cert certs/ca.ews.usdoj.crt -keyfile private/ca.key -out certs/ssl.crt -infiles certs/doj.localhost.local.csr

**Verify against CA**
openssl verify -CAfile ca.cert.pem doj.local.crt

### self Sign Certificate
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days XXX

### Create CA private key and Certificate
openssl req -config openssl.cnf -new -x509 -extensions v3_ca -keyout private/ca.key -out certs/ca.crt -days 3650

### Generate Self-signed Certificate and Key
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/httpd/ssl/apache.key -out /etc/httpd/ssl/apache.crt
