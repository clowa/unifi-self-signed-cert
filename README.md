# Overview 📋

This repository provides a configuration file and command to generate a self-signed SSL certificate with Subject Alternative Names (SANs) for a UniFi Network Controller setup. The SANs include common local domain names and IP addresses to ensure secure connections.

## Get Started 🙌

Command to generate a self-signed certificate with SANs using OpenSSL:

```bash
openssl req -x509 -nodes -newkey rsa:4096 \
  -keyout unifi.key -out unifi.crt -days 3650 \
  -config san.cnf -extensions req_ext
```

_Folks on macOS can add the certficate to the trusted certs via:_

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain unifi.crt
```
