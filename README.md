## Instructions for Encryption Decryption using RSA
# Note, you will need to download the openssl library. Macs come with it predownloaded, but possibly use homebrew or link below
[Windows SSl Download](https://slproweb.com/products/Win32OpenSSL.html)


This command generates a 1024 bit private key using the rsa cipher. You could hypothetically generate one using 2048
``` 
openssl genrsa -out private.pem 1024
```


Next, we will generate a publick key using the private key already created. 
```
openssl genrsa -in private.pem -out publick.pem -outform PEM -pubout
```

Create a miscellaneous file that you want to decrypt. This file needs to be a .txt

EX:
```
echo "This is a top secret message that only I can decrypt!" > secret.txt
```



Next we will encrypt our message!

```
openssl rsautl -encrypt -inkey publick.pem -pubin -in secret.txt -out encryption.bat
```


To really prove our mettle and moxy, delete the plaintext file containing our message. The only way now to know what we said is via decryption!


```
openssl rsautl -decrypt -inkey private.pem -in encryption.bat -out hacking.txt
```



Bonus: 
```
cat hacking.txt
```
Does the decrypted text match what you previously wrote?


Wow, what an awesome demo of simple decryption/encryption using the rsa cipher.

