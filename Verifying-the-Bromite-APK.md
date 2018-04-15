You should only download and install Bromite from the official website or Github releases at https://github.com/bromite/bromite/releases

# Signature verification

These are a few steps to verify the Bromite `.apk` file:

```sh
$ unzip -p arm_ChromeModernPublic.apk META-INF/BROMITEK.RSA | keytool -printcert
Owner: CN=csagan5, OU=Bromite, O=Bromite, L=Berlin, ST=Unknown, C=DE
Issuer: CN=csagan5, OU=Bromite, O=Bromite, L=Berlin, ST=Unknown, C=DE
Serial number: 1dcb268e
Valid from: Fri Jan 19 08:21:57 CET 2018 until: Sat Jan 07 08:21:57 CET 2068
Certificate fingerprints:
	 SHA1: DE:8C:70:41:39:40:E5:B6:93:A4:15:84:CB:D1:DD:2A:4D:6E:D4:2A
	 SHA256: E1:EE:5C:D0:76:D7:B0:DC:84:CB:2B:45:FB:78:B8:6D:F2:EB:39:A3:B6:C5:6B:A3:DC:29:2A:5E:0C:3B:95:04
Signature algorithm name: SHA256withRSA
Subject Public Key Algorithm: RSA (2048)
Version: 3

Extensions: 

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: B9 6A 06 77 B5 BB C0 CC   90 D6 93 9D 8E 23 2F D7  .j.w.........#/.
0010: 46 07 4D 1D                                        F.M.
]
]
```

# SHA256 certificate fingerprint

This is the current Bromite certificate fingerprint:
```
E1:EE:5C:D0:76:D7:B0:DC:84:CB:2B:45:FB:78:B8:6D:F2:EB:39:A3:B6:C5:6B:A3:DC:29:2A:5E:0C:3B:95:04
```
This fingerprint will not change unless needed by new APK (Android) standards.