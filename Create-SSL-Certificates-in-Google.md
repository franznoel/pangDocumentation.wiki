## Create SSL Certificate

Certificates are files. Create `key`, `csr` and `crt` files.

* `openssl genrsa -out example.key 2048`
* `openssl req -new -key example.key -out example.csr`
* `openssl x509 -req -days 365 -in example.csr -signkey example.key -out example.crt`

## Register Certificate in Google
Register the created certificate in Google. 

**Requirements:** Connect to Google Cloud with your account using `gcloud init`.

* `gcloud compute ssl-certificates create <example_name> --certificate <example_name>.crt --private-key <example_name>.key`

You may now use `<example_name>` on any servers
