### Ubuntu LAN
Run the following commands:
$ openssl genrsa -aes256 -out ca.key 4096
$ openssl req -new -x509 -days 3650 -key ca.key -out ca.crt
$ scp ca.key isaac.reeves-adm@10.0.5.5:'C:\Users\isaac.reeves-adm\Desktop\ca.key'
$ scp ca.crt isaac.reeves-adm@10.0.5.5:'C:\Users\isaac.reeves-adm\Desktop\ca.crt'

### AD01
Create a file named request.inf including the following

`[Version]
Signature="$Windows NT$"

[NewRequest]
Subject = "CN=ad01-isaac"
KeySpec = 1
KeyLength = 2048
Exportable = TRUE
MachineKeySet = TRUE
SMIME = FALSE
PrivateKeyArchive = FALSE
UserProtected = FALSE
UseExistingKeySet = FALSE
ProviderName = "Microsoft RSA SChannel Cryptographic Provider"
ProviderType = 12
RequestType = PKCS10
KeyUsage = 0xa0

[EnhancedKeyUsageExtension]
OID = 1.3.6.1.5.5.7.3.1 ; Server Authentication`

Launch an Administrator command prompt instance and browse to the folder that contains the file mentioned. Then enter the following command:

> certreq -new request.inf client.csr

### Ubuntu LAN
Make a new notepad file called v3ext.txt. Put the following in the file:

keyUsage=digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectKeyIdentifier=hash

In Terminal enter the following

$ scp -T isaac.reeves-adm@10.0.5.5:'C:\Users\isaac.reeves-adm\Desktop\client.csr' ./
$ openssl x509 -req -days 3650 - in client.csr -CA ca.crt -CAkey ca.key -extfile v3ext.txt -set_serial 01 -out client.crt

You can check if the file is created or read the file with the following command

$ openssl x509 -in client.crt -text

Then pass the file to the DC.

$ scp client.crt isaac.reeves-adm@10.0.5.5:'C:\Users\isaac.reeves-adm\Desktop\client.crt'

### AD01

Run the following command in the administrator command prompt:

> certreq -accept client.crt

Restart the Domain Controller and the process should be finished.