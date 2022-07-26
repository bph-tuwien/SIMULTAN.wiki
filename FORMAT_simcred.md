## General

simcred files store credentials of a user for projects in %appdata%\Simultan. The file is encrypted with the Application Encryption Key (AppSettings.EncryptionKey) to prevent easy access.

The files contain ; separated values, one entry per line.

 * Bool = 1 byte, 0 = False, else True
 * String: int32;string. Example: 4;asdf

```
	Name			Size Plaintext		Description

CREDENTIAL
	Project				string			Full path to the project file
	UserId				string			GUID in N format
	PasswordHash		string			byte[] in Base64 encoding
	EncryptionKey		string			byte[] in Base64 encoding