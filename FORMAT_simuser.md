### Contents

- [Info](#info)
- [Entities](#entities)
  - [User](#user)
- [Old Documentation](#old-documentation)
  - [General](#general)
  - [Format](#format)

# Info

`*.simuser` files store the users of the project. The file is AES encrypted with the key in `AppSettings.Instance.EncryptionKey`. Passwords are hashed. The first 16 bytes contain the salt, the next 20 bytes contain the password hash. Use `UsersManager.HashPassword` to create hashes.

The file contains a single `USERS` DXF section in which all the User entities are stored.

# Entities

## User

* 2 (`ENTITY_NAME`, type=string)\
  Value: `USER`
* 9001 (`USER_ID`, type=GUID)\
  Value: The users id
* 9002 (`USER_NAME`, type=string)\
  Value: The user name
* 9003 (`USER_PSW_HASH`, type=sting)\
  Value: The user password as a UTF8 byte array encoded in Base64
* 9004 (`USER_ROLE`, type=uint32/enum)\
  See [SimUserRole](FORMAT_codxf_enum#simuserrole)
* 9005 (`USER_ENCRYPTION_KEY`, type=string)\
  Value: The user encryption key byte array encoded in Base64

# Old Documentation

<details>

## General

Userfiles are encrypted with an Aes encryption. Key: `AppSettings.Instance.EncryptionKey`

Passwords are hashed. The first 16 bytes contain the salt, the next 20 bytes contain the password hash. Use `UsersManager.HashPassword` to create hashes.

## Format

The DXF file format contains the following codes, when not encrypted:

```diff
   code                             type                  semantics
   ___________________________________________________________________________________
-  9001                                                   the user id                .
-  cca583a9520e4b7ba4ff61a76b4ef077 GUID (N formatted string)                        .
+  9002                                                   the user name              .
+  admin                            string                                           .
-  9003                                                   the user role              .
-  @                                ComponentManagerType  serialized as a letter     .
+  9004                                                   the hash of the user       .
+  n2El7u1EzoR6k...OHmLTpxpL/lFhOB  byte[]                password                   .
```

</details>