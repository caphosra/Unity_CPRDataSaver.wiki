# How it works
First, convert your own class to a string using System.Xml.XmlSerializer.  
`your class ==Serialize==> string`  
After that, encrypt the converted character string using AES encryption.  
`string ==> byte[] ==AES==> byte[] ==> string`  
Finally, save the converted character string to the specified place !  
`string ==> PlayerPrefs, File etc.`  
When loading, do the opposite operation to this.