# Introduction
RSA signing adds an additional security to your project.

For example, if you are using the `provider.Github` then the connection is already secured using HTTPS. In this situation RSA signing 'only' prevents someone who hacked into your account from uploading a new update.
With this method your updates must be signed with your private key which the attacker shouldn't have.
If a file is modified then the update is going to fail.

# Getting started
After installing this project you should have the `rocket-update` command which provides the following features:
* Generate private and public keys
* Sign packages
* Verify packages

# Example

## 1. Generating your public and private key

```
$ rocket-update keygen
2021/01/17 10:39:02 Generating keys...
2021/01/17 10:39:04 Created private key: id_rsa
2021/01/17 10:39:04 Created public key: id_rsa.pub
```
**It is very important that you keep your private key (id_rsa) in a secure place!**

## 2. Sign your package
Example with your package folder being `binaries_windows`
```
$ rocket-update sign -key id_rsa -path binaries_windows
2021/01/17 12:05:01 Reading private key...
2021/01/17 12:05:01 Computing signatures...
2021/01/17 12:05:01 Writing binaries_windows\signatures.json ...
2021/01/17 12:05:01 Signed successfully! Don't forget to keep your private key in a safe place!
```

## 3. Verify that your package is signed (optionnal)
```
$ rocket-update verify -pubkey id_rsa.pub -path binaries_windows
2021/01/17 12:07:02 Reading public key...
2021/01/17 12:07:02 Reading binaries_windows\signatures.json ...
All files verified!
```

## 4. Setting up the secure provider



