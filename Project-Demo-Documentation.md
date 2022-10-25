# Demo 1
# 1.	Introduction

## 1.1.	Abbreviations
### 1.1.1.	Self-Sovereign Identity – SSI

The SSI system will act as a steppingstone into the world of digital identities, allowing users to have full control over their online assets. Digital Identities will be linked to users using real-world properties (such as biometrics) which will only allow the legitimate user access to their information. The legitimate user will also have control over the information made available to the public. The main purpose of the project is to explore the world and use cases around SSI and come up with exciting ideas to solve it.

# 2.	Class Diagrams

![image](https://user-images.githubusercontent.com/100567494/168190688-125b74bc-0624-440e-a4bc-3591c14142a5.png)
![image](https://user-images.githubusercontent.com/100567494/168190793-88a6d1d7-46bb-4b5e-8720-d56527842c24.png)

# 3.	User Characteristics

## 3.1.	Holder
Holders will be the owners of the digital identities. Holders will be able to manage identities they own, sign off (or decline) on new ones and have access to those identities and the data they possess. Identities will be linked to real-world data (like biometrics).

## 3.2.	Institute
The Institute can manage what the identity is (like add/remove attributes). Institutes will have unique codes to distinguish from each other and prevent fraudulent claims which are linked to domains. The Institutes will be able to implement functionality from our API and effortlessly incorporate our system into theirs to allow a smooth and easy transition for any interested users.

## 3.3.	Verifier (to be expanded)
Verifiers are 3rd party users that will be able to lookup the affiliation on an identity to ensure its validity.

# 4.	Functional Requirements

## 4.1.	Use Cases

### UCD1:
![image](https://user-images.githubusercontent.com/100567494/168191126-08b6d497-4821-46d2-8638-9ebc498443af.png)

### UCD2:
![image](https://user-images.githubusercontent.com/100567494/168191172-ed2ea2ac-8bad-4697-ad7a-43790cfc10c6.png)

### UCD3:
![image](https://user-images.githubusercontent.com/100567494/168191209-a87c0479-3e0d-461b-95fc-53b9d03b02e0.png)

## 4.2.	Requirements
Functional
* R1. The SSI-System shall enable Holders to manage their personal data.
  * R1.1. The SSI-System shall allow Holders to expose specific data to a requesting party.
  * R1.2. The SSI-System shall allow Holders to deny access to specific data requested from a party.
  * R1.3. The SSI-System shall allow Holders to revoke access to already exposed data.
  * R1.4. The SSI-System shall allow Holders to increase exposure of data to requesting parties.
  * R1.5. The SSI-System shall allow Holders to create an avatar for their identity.
* R2. The SSI-System shall enable Institutes to use our API resources to implement the system.
  * R2.1. The SSI-System shall allow Institutes to initialize sessions to link the Holder’s app to their platform.
  * R2.1. The SSI-System shall allow Institutes to manage the type of data needed to give the Holders meaning.
* R3. The SSI-System shall provide a cloud API
  * R3.1. The SSI-System shall provide OTP validation through the API.
  * R3.2. The SSI-System shall provide OTP initialization through the API.
  * R3.3. The SSI-System shall provide sessions to link to the API.

Non-Functional
  * NF1. The SSI-System shall be hosted on Azure.
  * NF2. The SSI-System shall store identity data in a decentralized manner.

	
## 4.3.	Subsystems
## 1. Blockchain layer
This is a decentralized system where SSI is stored and managed, this gives individuals control of their digital identities and ensure that it does not 
depend on any centralized authority and can never be taken away.
## 2.Session Subsystem
This subsystem will handle the issuer and verifier portal and session for managing the entity 
## 3. Mobile Subsystem
This is where the Holders will interact with their data.
## 4. 3rd Party Integration
This sub-system will integrate the parties that will be the issuer institutions and verifier

# 5. Quality Requirements
* The software must accommodate for secure storage of user info and certificates
* The software must be scalable for a large user base
* The software must be able to retrieve data at reasonable speeds
* The software must be straight to the point and easy for the user with no prior blockchain knowledge to use
* The software must be easily accessible from anywhere
* The software must be reliable in fetching the correct user data

# 6.	Trace-ability Matrix

![image](https://user-images.githubusercontent.com/100567494/168192022-c01935ac-c169-4a51-b9c8-52b76496c604.png)

# Demo 2
# 1.	Introduction

## 1.1.	Abbreviations
### 1.1.1.	Self-Sovereign Identity – SSI

The SSI system will act as a steppingstone into the world of digital identities, allowing users to have full control over their online assets. Digital Identities will be linked to users using real-world properties (such as biometrics) which will only allow the legitimate user access to their information. The legitimate user will also have control over the information made available to the public. The main purpose of the project is to explore the world and use cases around SSI and come up with exciting ideas to solve it.

# 2.	Class Diagrams
## Demo 1
![image](https://user-images.githubusercontent.com/100567494/168190688-125b74bc-0624-440e-a4bc-3591c14142a5.png)
![image](https://user-images.githubusercontent.com/100567494/168190793-88a6d1d7-46bb-4b5e-8720-d56527842c24.png)

## Version 2

# 3.	User Characteristics
## Demo 1
## 3.1.	Holder
Holders will be the owners of the digital identities. Holders will be able to manage identities they own, sign off (or decline) on new ones and have access to those identities and the data they possess. Identities will be linked to real-world data (like biometrics).

## 3.2.	Institute
The Institute can manage what the identity is (like add/remove attributes). Institutes will have unique codes to distinguish from each other and prevent fraudulent claims which are linked to domains. The Institutes will be able to implement functionality from our API and effortlessly incorporate our system into theirs to allow a smooth and easy transition for any interested users.

## 3.3.	Verifier (to be expanded)
Verifiers are 3rd party users that will be able to lookup the affiliation on an identity to ensure its validity.

## Version 2
## 3.1.	Issuer
Issuers will be the owners of the digital identities. Issuers will be able to manage identities they own, sign off (or decline) on new ones and have access to those identities and the data they possess. Identities will be linked to real-world data in the form of biometrics. Fingerprint biometrics will be used at this stage of the project, but further expansion into retinal and face recognition is proposed. 

## 3.2.	Organization
The Organization can manage what the identity is (like add/remove attributes). Organizations will have unique codes to distinguish from each other and prevent fraudulent claims which are linked to domains. The Organizations will be able to implement functionality from our API and effortlessly incorporate our system into theirs to allow a smooth and easy transition for any interested users. The binding between the Issuer and Organization will exist in the form of a contract with the user's signature, a basic foundation for Smart Contracts that will be introduced at a later stage. 

## 3.3.	Verifier (to be expanded)
Verifiers are 3rd party users that will be able to lookup the affiliation on an identity to ensure its validity.

# 4.	Functional Requirements

## 4.1.	Use Cases
### Version 1
### UCD1: SSI Registration
![image](https://user-images.githubusercontent.com/100567494/168191126-08b6d497-4821-46d2-8638-9ebc498443af.png)

### UCD2: Consent and Control of Issuer Data
![image](https://user-images.githubusercontent.com/100567494/168191172-ed2ea2ac-8bad-4697-ad7a-43790cfc10c6.png)

### UCD3: Identities held by Issuer
![Use Case 3](https://user-images.githubusercontent.com/100567494/172572408-9e119604-c4af-4d35-afd8-98f8b5c6e24e.jpeg)

### Version 2
### UCD1 & UCD2: Issuer Login/Registers on SSI System with Biometrics 
![Use Case 1_ Demo 2 (2)](https://user-images.githubusercontent.com/100567494/172468455-7deaee57-2bd8-4751-a59e-9dc9b75d3f4e.jpeg)

### UCD3 & UCD4: Issuer views and edits Profile Page
![Use Case 2_ Demo 2](https://user-images.githubusercontent.com/100567494/172570786-a0f3c2bb-6c1e-4838-8e4c-b6cc2d3f58c9.jpeg)

### UCD5: Issuer views Past and Pending Transactions
![Use Case 3_ Demo 2](https://user-images.githubusercontent.com/100567494/172571513-023fa115-9b17-45b5-b362-696f9b4d45a4.jpeg)


## 4.2.	Requirements
Functional
* R1. The SSI-System shall allow Users to manage their data.
    * R1.1. The SSI-System shall allow Users to register with biometric data.
    * R1.2. The SSI-System shall allow Users to login with biometric data.
    * R1.3. The SSI-System shall allow Users to approve requests for stored and encrypted-data.
    * R1.4. The SSI-System shall allow Users to deny requests for stored and encrypted-data.
    * R1.5. The SSI-System shall allow Users to update stored encrypted-data.
        * R1.5.1. The SSI-System shall allow Users to edit stored attribute values.
        * R1.5.2. The SSI-System shall allow Users to add and store attributes.
        * R1.5.3. The SSI-System shall allow Users to remove stored attributes.

* R2. The SSI-System shall allow Institutes/organizations to manage their credentials.
    * R2.1. The SSI-System shall allow Organizations to register credentials.
    * R2.2. The SSI-System shall allow Organizations to manage credential templates.
        * R2.2.1. The SSI-System shall allow Organizations to add attributes within credentials.
        * R2.2.2. The SSI-System shall allow Organizations to remove attributes within credentials.

* R3. The SSI-System shall allow data requests.
    * R3.1. The SSI-System shall allow Organizations to request data.
    * R3.2. The SSI-System shall allow Users to request data.

* R4. The SSI-System shall allow User-Organization authentication.
    * R4.1. The SSI-System shall allow Organizations to create sessions.
    * R4.2. The SSI-System shall allow Users to join sessions.
    * R4.3. The SSI-System shall allow data requests through sessions.

Non-Functional
  * NF1. The SSI-System shall be hosted on Azure.
  * NF2. The SSI-System shall store identity data in a decentralized manner.

	
## 4.3.	Subsystems
## 1. Blockchain layer
This is a decentralized system where SSI is stored and managed, this gives individuals control of their digital identities and ensure that it does not 
depend on any centralized authority and can never be taken away.
## 2. Session Subsystem
This subsystem will handle the issuer and verifier portal and session for managing the entity 
## 3. Mobile Subsystem
This is where the Holders will interact with their data.
## 4. 3rd Party Integration
This sub-system will integrate the parties that will be the issuer institutions and verifier

# 5. Quality Requirements
* The software must accommodate for secure storage of user info and certificates
* The software must be scalable for a large user base
* The software must be able to retrieve data at reasonable speeds
* The software must be straight to the point and easy for the user with no prior blockchain knowledge to use
* The software must be easily accessible from anywhere
* The software must be reliable in fetching the correct user data

# 6.	Trace-ability Matrix

![image](https://user-images.githubusercontent.com/100567494/168192022-c01935ac-c169-4a51-b9c8-52b76496c604.png)

# Demo 3
# 1.	Introduction

## 1.1.	Abbreviations
### 1.1.1.	Self-Sovereign Identity – SSI

The SSI system will act as a steppingstone into the world of digital identities, allowing users to have full control over their online assets. Digital Identities will be linked to users using real-world properties (such as biometrics) which will only allow the legitimate user access to their information. The legitimate user will also have control over the information made available to the public. The main purpose of the project is to explore the world and use cases around SSI and come up with exciting ideas to solve it.

# 2.	Class Diagrams
## Version 1 
![image](https://user-images.githubusercontent.com/100567494/168190688-125b74bc-0624-440e-a4bc-3591c14142a5.png)
![image](https://user-images.githubusercontent.com/100567494/168190793-88a6d1d7-46bb-4b5e-8720-d56527842c24.png)


# 3.	User Characteristics
## Version 1
## 3.1.	Holder
Holders will be the owners of the digital identities. Holders will be able to manage identities they own, sign off (or decline) on new ones and have access to those identities and the data they possess. Identities will be linked to real-world data (like biometrics).

## 3.2.	Institute
The Institute can manage what the identity is (like add/remove attributes). Institutes will have unique codes to distinguish from each other and prevent fraudulent claims which are linked to domains. The Institutes will be able to implement functionality from our API and effortlessly incorporate our system into theirs to allow a smooth and easy transition for any interested users.

## 3.3.	Verifier (to be expanded)
Verifiers are 3rd party users that will be able to lookup the affiliation on an identity to ensure its validity.

## Version 2
## 3.1.	Issuer
Issuers will be the owners of the digital identities. Issuers will be able to manage identities they own, sign off (or decline) on new ones and have access to those identities and the data they possess. Identities will be linked to real-world data in the form of biometrics. Fingerprint biometrics will be used at this stage of the project, but further expansion into retinal and face recognition is proposed. 

## 3.2.	Organization
The Organization can manage what the identity is (like add/remove attributes). Organizations will have unique codes to distinguish from each other and prevent fraudulent claims which are linked to domains. The Organizations will be able to implement functionality from our API and effortlessly incorporate our system into theirs to allow a smooth and easy transition for any interested users. The binding between the Issuer and Organization will exist in the form of a contract with the user's signature, a basic foundation for Smart Contracts that will be introduced at a later stage. 

## 3.3.	Verifier (to be expanded)
Verifiers are 3rd party users that will be able to lookup the affiliation on an identity to ensure its validity.

# 4.	Functional Requirements

## 4.1.	Use Cases
### Version 1
### UCD1: SSI Registration
![image](https://user-images.githubusercontent.com/100567494/168191126-08b6d497-4821-46d2-8638-9ebc498443af.png)

### UCD2: Consent and Control of Issuer Data
![image](https://user-images.githubusercontent.com/100567494/168191172-ed2ea2ac-8bad-4697-ad7a-43790cfc10c6.png)

### UCD3: Identities held by Issuer
![Use Case 3](https://user-images.githubusercontent.com/100567494/172572408-9e119604-c4af-4d35-afd8-98f8b5c6e24e.jpeg)

### Version 2
### UCD1 & UCD2: Issuer Login/Registers on SSI System with Biometrics 
![Use Case 1_ Demo 2 (2)](https://user-images.githubusercontent.com/100567494/172468455-7deaee57-2bd8-4751-a59e-9dc9b75d3f4e.jpeg)

### UCD3 & UCD4: Issuer views and edits Profile Page
![Use Case 2_ Demo 2](https://user-images.githubusercontent.com/100567494/172570786-a0f3c2bb-6c1e-4838-8e4c-b6cc2d3f58c9.jpeg)

### UCD5: Issuer views Past and Pending Transactions
![Use Case 3_ Demo 2](https://user-images.githubusercontent.com/100567494/172571513-023fa115-9b17-45b5-b362-696f9b4d45a4.jpeg)

### Version 3
### UCD1 & UCD2: Issuer Login/Registers on SSI System with Biometrics
![image](https://user-images.githubusercontent.com/100567494/181521864-ea6442e0-2f89-42a9-bb02-3bc40abbc6e2.png)

### UCD3 & UCD4: Issuer views and edits Profile Page
![image](https://user-images.githubusercontent.com/100567494/181521995-26bc25aa-3c00-493b-b223-694d350263fd.png)

### UCD5: Issuer views Past and Pending Transactions
![image](https://user-images.githubusercontent.com/100567494/181522093-104c0e34-52ca-4246-acb0-7b6d0d754c05.png)

### UCD6: Issuer sets permissions for data sharing 
![image](https://user-images.githubusercontent.com/100567494/181521491-3f76ad91-4f38-4ed2-ab48-6ac37507201e.png)

## 4.2.	Requirements
Functional
* R1. The SSI-System shall allow Users to manage their data.
    * R1.1. The SSI-System shall allow Users to register with biometric data.
    * R1.2. The SSI-System shall allow Users to login with biometric data.
    * R1.3. The SSI-System shall allow Users to approve requests for stored and encrypted-data.
    * R1.4. The SSI-System shall allow Users to deny requests for stored and encrypted-data.
    * R1.5. The SSI-System shall allow Users to update stored encrypted-data.
        * R1.5.1. The SSI-System shall allow Users to edit stored attribute values.
        * R1.5.2. The SSI-System shall allow Users to add and store attributes.
        * R1.5.3. The SSI-System shall allow Users to remove stored attributes.

* R2. The SSI-System shall allow Institutes/organizations to manage their credentials.
    * R2.1. The SSI-System shall allow Organizations to register credentials.
    * R2.2. The SSI-System shall allow Organizations to manage credential templates.
        * R2.2.1. The SSI-System shall allow Organizations to add attributes within credentials.
        * R2.2.2. The SSI-System shall allow Organizations to remove attributes within credentials.

* R3. The SSI-System shall allow data requests.
    * R3.1. The SSI-System shall allow Organizations to request data.
    * R3.2. The SSI-System shall allow Users to request data.

* R4. The SSI-System shall allow User-Organization authentication.
    * R4.1. The SSI-System shall allow Organizations to create sessions.
    * R4.2. The SSI-System shall allow Users to join sessions.
    * R4.3. The SSI-System shall allow data requests through sessions.

Non-Functional
  * NF1. The SSI-System shall be hosted on Azure.
  * NF2. The SSI-System shall store identity data in a decentralized manner.

	
## 4.3.	Subsystems
## 1. Blockchain layer
This is a decentralized system where SSI is stored and managed, this gives individuals control of their digital identities and ensure that it does not 
depend on any centralized authority and can never be taken away.
## 2. Session Subsystem
This subsystem will handle the issuer and verifier portal and session for managing the entity 
## 3. Mobile Subsystem
This is where the Holders will interact with their data.
## 4. 3rd Party Integration
This sub-system will integrate the parties that will be the issuer institutions and verifier

# 5. Quality Requirements
## Version 1
* The software must accommodate for secure storage of user info and certificates
* The software must be scalable for a large user base
* The software must be able to retrieve data at reasonable speeds
* The software must be straight to the point and easy for the user with no prior blockchain knowledge to use
* The software must be easily accessible from anywhere
* The software must be reliable in fetching the correct user data

## Version 2
a. Security
* A core requirement is that of data and identity security. The system must only allow access to sensitive data through use of a decryption key, which can only be accessed via biometric data (thus unique to each user).
* Data transfers over the internet should be secure, thus HTTPS protocol with TLS should be used on Layer 4.

b. Reliability
* Since data is linked to biometrics, the chance for data loss is limited to the user losing their biometric identity (nearly impossible).
* The decryption needs to validate successful data decryption to ensure no invalid data is transmitted. Thus a value will be stored and tested each time data is decrypted.

c. Availability
* Since having access to your data anywhere and anytime is crucial, the system should have an ideal uptime of between 95%-99%.

d. Scalability
* The decentralized version of the app will allow high scalability, however at its current centralized state, it should be able to allow at least 20 requests per minute.

e. Portability
* The SSI app/system needs to be used interchangeably between different devices for the same user, retaining the same data/functionality. 1 user with multiple supported devices should have the same functionality on each separate device.
* Since the app/system will be a cloud hosted service, it will be available/usable/installable on devices with internet connection. Thus the app will be 100% available to anyone with internet access and supported devices.

f. Usability
* The system gives a user full control of their data and identity. This control should not overwhelm the user, but be easily and efficiently managed.
* The system should be accessible anywhere where the user has access to internet and a smart phone (for biometric authentication).

g. Compatibility
* The system/app should not be constricted by use of different devices. Smart phones should be able to interact with different versions/brands as long as both have biometric capabilities.
* Ensure different biometric data from different devices are interchangeable.

## Version 3 
![image](https://user-images.githubusercontent.com/100567494/181603146-1351699a-a319-4e52-acdd-bf48765d25d2.png)

a. Security
* A core requirement is that of data and identity security. The system must only allow access to sensitive data through use of a decryption key, which can only be accessed via biometric data (thus unique to each user).
* Data transfers over the internet should be secure, thus HTTPS protocol with TLS should be used on Layer 4.
* The Ethereum blockchain is heavily secured and has experienced only four large scale attacks in its long history. Recovery from these breaches was efficient, with minimal data loss. 

b. Reliability
* Since data is linked to biometrics, the chance for data loss is limited to the user losing their biometric identity (nearly impossible).
* The decryption needs to validate successful data decryption to ensure no invalid data is transmitted. Thus a value will be stored and tested each time data is decrypted.
* The Ethereum blockchain is reliable by nature, as seen by the uptime and very few attacks and issues. 

c. Availability
* The Ethereum Blockchain on which the system is based has an uptime of 100%. The high uptime can be attributed to decentralization and security. Decentralization ensures availability of the blockchain in many instances, simultaneously. Ethereum, as one of the older cryptocurrencies, is well-known by developers, allowing them to plan for and solve unforeseen issues before they occur. 

d. Scalability
* The decentralized version of the app allows high scalability, where its previous centralized state, allowed for at least 20 requests per minute.
* Ethereum Blockchain allows for 30 transactions per second

e. Portability
* The SSI app/system needs to be used interchangeably between different devices for the same user, retaining the same data/functionality. One user with multiple supported devices should have the same functionality on each separate device.
* Since the app/system will be a cloud hosted service, it will be available/usable/installable on devices with internet connection. Thus the app will be 100% available to anyone with internet access and supported devices.
* The blockchain is also accessible to anyone using the app, via the Smart Contract, set up for that purpose. The Decentralization of the app and Ethereum itself contributes to its portability. 

f. Usability
* The system gives a user full control of their data and identity. This control should not overwhelm the user but be easily and efficiently managed.
* The system should be accessible anywhere where the user has access to internet and a smart phone (for biometric authentication).
* The user does not have to understand blockchain or deal with the technicalities surrounding Ethereum. They can simply transact and the system handles the complexities. 

g. Compatibility
* The system/app should not be constricted by use of different devices. Smart phones should be able to interact with different versions/brands as long as both have biometric capabilities.
* Ensure different biometric data from different devices are interchangeable.
	

# 6. Trace-ability Matrix

![image](https://user-images.githubusercontent.com/100567494/168192022-c01935ac-c169-4a51-b9c8-52b76496c604.png)

# 7. Technology Requirements

## User
* The user will be able to access the SSI system and application via PC, Desktop, tablet and smart phone
* Since the system is decentralized, it has no device-specific requirements to support the system, aside from an internet connection. 

## Developer
* A developer wishing to run the system in their local environment must have a computer that can run the API, Front-end application, Smart Contract and 
  test blockchain (Sufficient memory and computing power) 
* An IDE such as Visual Studio is the recommended environment to set-up the repository
* See Technical Installation Guide for more specific requirements


# 8. Technical Installation Manual 

[Technical Installation Manual](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9209061/Technical.Installation.Manual.pdf)

# 9. User Manual 

[User Manual](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9209064/User.Manual.pdf)


# 10. Coding Standards

[Coding Standards Document](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9209091/Coding.Standards.Document.pdf)


# Demo 4
# 1.	Introduction

## 1.1.	Abbreviations
### 1.1.1.	Self-Sovereign Identity – SSI

The SSI system will act as a steppingstone into the world of digital identities, allowing users to have full control over their online assets. Digital Identities will be linked to users using real-world properties (such as biometrics) which will only allow the legitimate user access to their information. The legitimate user will also have control over the information made available to the public. The main purpose of the project is to explore the world and use cases around SSI and come up with exciting ideas to solve it.

# 2.	Class Diagrams
## Version 1
![image](https://user-images.githubusercontent.com/100567494/168190688-125b74bc-0624-440e-a4bc-3591c14142a5.png)
![image](https://user-images.githubusercontent.com/100567494/168190793-88a6d1d7-46bb-4b5e-8720-d56527842c24.png)


# 3.	User Characteristics
## Version 1
## 3.1.	Holder
Holders will be the owners of the digital identities. Holders will be able to manage identities they own, sign off (or decline) on new ones and have access to those identities and the data they possess. Identities will be linked to real-world data (like biometrics).

## 3.2.	Institute
The Institute can manage what the identity is (like add/remove attributes). Institutes will have unique codes to distinguish from each other and prevent fraudulent claims which are linked to domains. The Institutes will be able to implement functionality from our API and effortlessly incorporate our system into theirs to allow a smooth and easy transition for any interested users.

## 3.3.	Verifier (to be expanded)
Verifiers are 3rd party users that will be able to lookup the affiliation on an identity to ensure its validity.

## Versions 2, 3 & 4
## 3.1.	Issuer
Issuers will be the owners of the digital identities. Issuers will be able to manage identities they own, sign off (or decline) on new ones and have access to those identities and the data they possess. Identities will be linked to real-world data in the form of biometrics. Fingerprint biometrics will be used at this stage of the project, but further expansion into retinal and face recognition is proposed. 

## 3.2.	Organization
The Organization can manage what the identity is (like add/remove attributes). Organizations will have unique codes to distinguish from each other and prevent fraudulent claims which are linked to domains. The Organizations will be able to implement functionality from our API and effortlessly incorporate our system into theirs to allow a smooth and easy transition for any interested users. The binding between the Issuer and Organization exists in the form of a contract with the user's signature, a basic foundation for Smart Contracts.

## 3.3.	Credential Authority
Credential Authorities are 3rd party users that will be able to lookup the affiliation on an identity to ensure its validity.

# 4.	Functional Requirements

## 4.1.	Use Cases
### Version 1
### UCD1: SSI Registration
![image](https://user-images.githubusercontent.com/100567494/168191126-08b6d497-4821-46d2-8638-9ebc498443af.png)

### UCD2: Consent and Control of Issuer Data
![image](https://user-images.githubusercontent.com/100567494/168191172-ed2ea2ac-8bad-4697-ad7a-43790cfc10c6.png)

### UCD3: Identities held by Issuer
![Use Case 3](https://user-images.githubusercontent.com/100567494/172572408-9e119604-c4af-4d35-afd8-98f8b5c6e24e.jpeg)

### Version 2
### UCD1 & UCD2: Issuer Login/Registers on SSI System with Biometrics 
![Use Case 1_ Demo 2 (2)](https://user-images.githubusercontent.com/100567494/172468455-7deaee57-2bd8-4751-a59e-9dc9b75d3f4e.jpeg)

### UCD3 & UCD4: Issuer views and edits Profile Page
![Use Case 2_ Demo 2](https://user-images.githubusercontent.com/100567494/172570786-a0f3c2bb-6c1e-4838-8e4c-b6cc2d3f58c9.jpeg)

### UCD5: Issuer views Past and Pending Transactions
![Use Case 3_ Demo 2](https://user-images.githubusercontent.com/100567494/172571513-023fa115-9b17-45b5-b362-696f9b4d45a4.jpeg)

### Version 3
### UCD1 & UCD2: Issuer Login/Registers on SSI System with Biometrics
![image](https://user-images.githubusercontent.com/100567494/181521864-ea6442e0-2f89-42a9-bb02-3bc40abbc6e2.png)

### UCD3 & UCD4: Issuer views and edits Profile Page
![image](https://user-images.githubusercontent.com/100567494/181521995-26bc25aa-3c00-493b-b223-694d350263fd.png)

### UCD5: Issuer views Past and Pending Transactions
![image](https://user-images.githubusercontent.com/100567494/181522093-104c0e34-52ca-4246-acb0-7b6d0d754c05.png)

### UCD6: Issuer sets permissions for data sharing 
![image](https://user-images.githubusercontent.com/100567494/181521491-3f76ad91-4f38-4ed2-ab48-6ac37507201e.png)

### Version 4
### UCD1: Interaction with data Marketplace
![Use Case 6_ Demo 2](https://user-images.githubusercontent.com/100567494/193156476-f945c3ab-980a-4cf1-a567-29d2626c2e07.png)

## 4.2.	Requirements
Functional
* R1. The SSI-System shall allow Users to manage their data.
    * R1.1. The SSI-System shall allow Users to register with biometric data.
    * R1.2. The SSI-System shall allow Users to login with biometric data.
    * R1.3. The SSI-System shall allow Users to approve requests for stored and encrypted-data.
    * R1.4. The SSI-System shall allow Users to deny requests for stored and encrypted-data.
    * R1.5. The SSI-System shall allow Users to update stored encrypted-data.
        * R1.5.1. The SSI-System shall allow Users to edit stored attribute values.
        * R1.5.2. The SSI-System shall allow Users to add and store attributes.
        * R1.5.3. The SSI-System shall allow Users to remove stored attributes.

* R2. The SSI-System shall allow Institutes/organizations to manage their credentials.
    * R2.1. The SSI-System shall allow Organizations to register credentials.
    * R2.2. The SSI-System shall allow Organizations to manage credential templates.
        * R2.2.1. The SSI-System shall allow Organizations to add attributes within credentials.
        * R2.2.2. The SSI-System shall allow Organizations to remove attributes within credentials.

* R3. The SSI-System shall allow data requests.
    * R3.1. The SSI-System shall allow Organizations to request data.
    * R3.2. The SSI-System shall allow Users to request data.

* R4. The SSI-System shall allow User-Organization authentication.
    * R4.1. The SSI-System shall allow Organizations to create sessions.
    * R4.2. The SSI-System shall allow Users to join sessions.
    * R4.3. The SSI-System shall allow data requests through sessions.

Non-Functional
  * NF1. The SSI-System shall be hosted on Azure.
  * NF2. The SSI-System shall store identity data in a decentralized manner.

	
## 4.3.	Subsystems
## 1. Blockchain layer
This is a decentralized system where SSI is stored and managed, this gives individuals control of their digital identities and ensure that it does not 
depend on any centralized authority and can never be taken away.
## 2. Session Subsystem
This subsystem will handle the issuer and verifier portal and session for managing the entity 
## 3. Mobile Subsystem
This is where the Holders will interact with their data in the form of sharing data, granting, and denying access. Holders will have access to the Marketplace functionality to monetize their data by selling it to third-party organizations. 
## 4. Third-Party Integration
This sub-system will integrate the parties that will be the third-party institutions and credential authorities. These institutions can use the Marketplace functionality to buy user data. 

# 5. Quality Requirements
## Version 1
* The software must accommodate for secure storage of user info and certificates
* The software must be scalable for a large user base
* The software must be able to retrieve data at reasonable speeds
* The software must be straight to the point and easy for the user with no prior blockchain knowledge to use
* The software must be easily accessible from anywhere
* The software must be reliable in fetching the correct user data

## Version 2
a. Security
* A core requirement is that of data and identity security. The system must only allow access to sensitive data through use of a decryption key, which can only be accessed via biometric data (thus unique to each user).
* Data transfers over the internet should be secure, thus HTTPS protocol with TLS should be used on Layer 4.

b. Reliability
* Since data is linked to biometrics, the chance for data loss is limited to the user losing their biometric identity (nearly impossible).
* The decryption needs to validate successful data decryption to ensure no invalid data is transmitted. Thus a value will be stored and tested each time data is decrypted.

c. Availability
* Since having access to your data anywhere and anytime is crucial, the system should have an ideal uptime of between 95%-99%.

d. Scalability
* The decentralized version of the app will allow high scalability, however at its current centralized state, it should be able to allow at least 20 requests per minute.

e. Portability
* The SSI app/system needs to be used interchangeably between different devices for the same user, retaining the same data/functionality. 1 user with multiple supported devices should have the same functionality on each separate device.
* Since the app/system will be a cloud hosted service, it will be available/usable/installable on devices with internet connection. Thus the app will be 100% available to anyone with internet access and supported devices.

f. Usability
* The system gives a user full control of their data and identity. This control should not overwhelm the user, but be easily and efficiently managed.
* The system should be accessible anywhere where the user has access to internet and a smart phone (for biometric authentication).

g. Compatibility
* The system/app should not be constricted by use of different devices. Smart phones should be able to interact with different versions/brands as long as both have biometric capabilities.
* Ensure different biometric data from different devices are interchangeable.

## Version 3 
![image](https://user-images.githubusercontent.com/100567494/181603146-1351699a-a319-4e52-acdd-bf48765d25d2.png)

a. Security
* A core requirement is that of data and identity security. The system must only allow access to sensitive data through use of a decryption key, which can only be accessed via biometric data (thus unique to each user).
* Data transfers over the internet should be secure, thus HTTPS protocol with TLS should be used on Layer 4.
* The Ethereum blockchain is heavily secured and has experienced only four large scale attacks in its long history. Recovery from these breaches was efficient, with minimal data loss. 

b. Reliability
* Since data is linked to biometrics, the chance for data loss is limited to the user losing their biometric identity (nearly impossible).
* The decryption needs to validate successful data decryption to ensure no invalid data is transmitted. Thus a value will be stored and tested each time data is decrypted.
* The Ethereum blockchain is reliable by nature, as seen by the uptime and very few attacks and issues. 

c. Availability
* The Ethereum Blockchain on which the system is based has an uptime of 100%. The high uptime can be attributed to decentralization and security. Decentralization ensures availability of the blockchain in many instances, simultaneously. Ethereum, as one of the older cryptocurrencies, is well-known by developers, allowing them to plan for and solve unforeseen issues before they occur. 

d. Scalability
* The decentralized version of the app allows high scalability, where its previous centralized state, allowed for at least 20 requests per minute.
* Ethereum Blockchain allows for 30 transactions per second

e. Portability
* The SSI app/system needs to be used interchangeably between different devices for the same user, retaining the same data/functionality. One user with multiple supported devices should have the same functionality on each separate device.
* Since the app/system will be a cloud hosted service, it will be available/usable/installable on devices with internet connection. Thus the app will be 100% available to anyone with internet access and supported devices.
* The blockchain is also accessible to anyone using the app, via the Smart Contract, set up for that purpose. The Decentralization of the app and Ethereum itself contributes to its portability. 

f. Usability
* The system gives a user full control of their data and identity. This control should not overwhelm the user but be easily and efficiently managed.
* The system should be accessible anywhere where the user has access to internet and a smart phone (for biometric authentication).
* The user does not have to understand blockchain or deal with the technicalities surrounding Ethereum. They can simply transact and the system handles the complexities. 

g. Compatibility
* The system/app should not be constricted by use of different devices. Smart phones should be able to interact with different versions/brands as long as both have biometric capabilities.
* Ensure different biometric data from different devices are interchangeable.

## Version 4
![image](https://user-images.githubusercontent.com/100567494/181603146-1351699a-a319-4e52-acdd-bf48765d25d2.png)

a. Security
* A core requirement is that of data and identity security. The system must only allow access to sensitive data through use of a decryption key, which can only be accessed via biometric data (thus unique to each user).
* Data transfers over the internet should be secure, thus HTTPS protocol with TLS should be used on Layer 4.
* The Ethereum blockchain is heavily secured and has experienced only four large scale attacks in its long history. Recovery from these breaches was efficient, with minimal data loss. 
* User data and secrets are encrypted using secure encryption keys. 

b. Reliability
* Since data is linked to biometrics, the chance for data loss is limited to the user losing their biometric identity (nearly impossible).
* The decryption needs to validate successful data decryption to ensure no invalid data is transmitted. Thus a value will be stored and tested each time data is decrypted.
* The Ethereum blockchain is reliable by nature, as seen by the uptime and very few attacks and issues. 

c. Availability
* The Ethereum Blockchain on which the system is based has an uptime of 100%. The high uptime can be attributed to decentralization and security. Decentralization ensures availability of the blockchain in many instances, simultaneously. Ethereum, as one of the older cryptocurrencies, is well-known by developers, allowing them to plan for and solve unforeseen issues before they occur. 

![Availability Metric](https://user-images.githubusercontent.com/100567494/193154139-ee9414cb-a0e4-4689-a1bc-57f36b72f0c2.png)

d. Scalability
* The decentralized version of the app allows high scalability, where its previous centralized state, allowed for at least 20 requests per minute.
* Ethereum Blockchain allows for 30 transactions per second

![Scalability Metric](https://user-images.githubusercontent.com/100567494/193154214-22452aca-43a1-447d-8f5c-cc9a3f87e558.png)

e. Portability
* The SSI app/system needs to be used interchangeably between different devices for the same user, retaining the same data/functionality. One user with multiple supported devices should have the same functionality on each separate device.
* Since the app/system will be a cloud hosted service, it will be available/usable/installable on devices with internet connection. Thus the app will be 100% available to anyone with internet access and supported devices.
* The blockchain is also accessible to anyone using the app, via the Smart Contract, set up for that purpose. The Decentralization of the app and Ethereum itself contributes to its portability. 

f. Usability
* The system gives a user full control of their data and identity. This control should not overwhelm the user but be easily and efficiently managed.
* The system should be accessible anywhere where the user has access to internet and a smart phone (for biometric authentication).
* The user does not have to understand blockchain or deal with the technicalities surrounding Ethereum. They can simply transact and the system handles the complexities. 

g. Compatibility
* The system/app should not be constricted by use of different devices. Smart phones should be able to interact with different versions/brands as long as both have biometric capabilities.
* Ensure different biometric data from different devices are interchangeable.
	

# 6. Trace-ability Matrix

![image](https://user-images.githubusercontent.com/100567494/168192022-c01935ac-c169-4a51-b9c8-52b76496c604.png)

# 7. Technology Requirements

## User
* The user will be able to access the SSI system and application via PC, Desktop, tablet and smart phone
* Since the system is decentralized, it has no device-specific requirements to support the system, aside from an internet connection. 

## Developer
* A developer wishing to run the system in their local environment must have a computer that can run the API, Front-end application, Smart Contract and 
  test blockchain (Sufficient memory and computing power) 
* An IDE such as Visual Studio is the recommended environment to set-up the repository
* See Technical Installation Guide for more specific requirements


# 8. Technical Installation Manual 

[Technical Installation Manual](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9682521/Technical.Installation.Manual.pdf)


# 9. User Manual 


[User Manual](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9682519/User.Manual.pdf)


# 10. Coding Standards


[Coding Standards](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9682504/Coding.Standards.-.Code.of.Duty.SSI.pdf)

# 11. Architectural Structural Design & Requirements 

[Architectural Structural Design & Requirements](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9682518/Architectural.Structural.Design.Requirements.-.Code.of.Duty.SSI.pdf)

# 12. Deployment Model 

[Deployment Model](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9679464/Deployment.Model.-.Code.of.Duty.SSI.pdf)

# 13. Literature Review 

[Literature Review](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9679466/Literature.Review.-.Code.of.Duty.Exploring.SSI.pdf)

# 14. Testing Standards

[Testing Standards](https://github.com/COS301-SE-2022/Exploring-Self-Sovereign-Identity/files/9691928/Testing.Standards.-.Final.pdf)

