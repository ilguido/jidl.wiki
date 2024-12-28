Some sensitive data, that is login credentials etc., can be encrypted for better security.

JIDL currently support AES128-CBC encryption. JIDL assumes the cryptographic key to be generated with the PBKDF2 algorithm, 128 iterations, SHA1 as message digest.

# Example

The word _secretkey_ is the chosen cryptographic key, in plain text.

The encrypted key should be generated with the following openssl command:

`openssl enc -aes-128-cbc -pbkdf2 -iter 128 -md sha1 -k secretkey -P`

Openssl generate an encrypted key (_e.g._ F3086B103C82C15E65F9F345DE8A6C26), salt and initialization vector (_e.g._ 19EBB499220E7C0F55F0DACB89B26A0B).

Using those encrypted key and initialization vector, the encrypted data should be generated with the following command:

`openssl enc -aes-128-cbc -K F3086B103C82C15E65F9F345DE8A6C26 -iv 19EBB499220E7C0F55F0DACB89B26A0B -a`

Keep the key in plain text in the [[configuration file]].

Keep the salt, the initialization vector and the encrypted data in the [[database]], all Base64 econded.