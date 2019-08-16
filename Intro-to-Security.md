These are notes from a Power Hour given by Amanda Iverson, an instructor at Code Fellows, on August 16, and the topic was 'Intro to Web Security.' 

Some of the takeaways from the talk included general information about web security. 

HTTP includes privacy, integrity and identification 

## Definitions:  

* HTTPS - hypertext transfer protocol 
* SSL - Secure Socket Layer 
* TLS - Transport Layer Security 

## Interesting:   
* TLS 1.0 is very insecure, and is a "huge no-no" to use. 
* Encryption has keys; there are two types of keys  
** Type 1 involves having one key that both encrypts and decrypts.  
** Type 2 involves having 2 keys; one key is public, which allows decryption. The other key is private and is limited to encryption, and thus is only used by the person/organization who is doing the encryption. Type 2 is called Asymmetric Key Algorithm 

## There are 3 types of certificates  

* Domain validation - cheap and easy to get, and very basic 
* Organization validation - checks the organization behind the certification 
* Extended validation - it is very expensive. May include huge business and banking companies, companies that take personal info. It is very expensive to get and takes a long time. 