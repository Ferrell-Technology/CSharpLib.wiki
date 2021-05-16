Currently there are three methods defined in this class:
* `Encrypt(string text, string password);` - Encrypts the given text with the specified password and returns the encrypted string
* `Decrypt(string encryptedText, string password);` - Decrypts an encrypted string using the specified password and returns the decrypted text
* `GenerateHash(string text);` - Generates a hash from the passed text and returns the hash.*

*NOTE: The method GenerateHash() is one-way: The returned hash cannot be decrypted.