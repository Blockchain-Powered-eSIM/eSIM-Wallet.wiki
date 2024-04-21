Welcome to the LPA wiki!

_This wiki is documented with the motivation of breaking down LPA(Location Profile Assistant) for everyone to understand._

Before getting into it, make sure to cover [breakdown of eSIM Technology and Key Integration Point for building an eSIM wallet](https://github.com/Blockchain-Powered-eSIM/LPA/wiki/eSIM) to understand traditional LPA.

# LPA

Blockchain Powered eSIM LPA App is an open source project which provides simple UX for managing eSIM profiles and blockchain wallets.
The below operations are work in progress to achieve EID access for to _identity end user_ uniquely for **Smart Contract Wallet** creation.

- Access to the EID requires carrier privilege or the READ_PRIVILEGED_PHONE_STATE permission in Android as we are interacting with eUICC module.
    - EUICC Manager API
        - [ ]  Fetch EID
    - Telephony Manager API
        
        ✅ Fetch Phone Number 
        
    - Subscription Manager API
        
        ✅Fetch Carrier Name (recognises the network)
        
        ✅Fetch Country Code
        
        ✅Fetch SIM State (Subscription Details and Network availability)
        
        - [ ]  Fetch ICCID (Serial number of SIM)
        
        ✅Fetch SIM Slot Index
        
        ✅Fetch Subscription ID
        

**EID AND ICCID ARE STORED ON EUICC SECURE ELEMENT,**

**REQUIRES ACESS FROM CARRIER APPLICATIONS AND/OR SYSTEM APPLICATION .**

## Testing Methodologies

### Motivation

Successfully fetch EID and show it on the App UI.

*The reason is the identify users’ uniquely.*

<aside>
💡 EID access requires CARRIER PRIVILEGES or Privilege Phone State Permission

</aside>

## Mitigation

To mitigate this issue for the MVP we are creating a custom fingerprint that act as unique identifier for now.

<aside>
💡 This is a temporary solution until we get privileges.

</aside>

### APK Testing

**The app in detail in explained in the last section as LPA(APP)**

Clone the [[repo](https://github.com/Blockchain-Powered-eSIM/LPA)](https://github.com/Blockchain-Powered-eSIM/LPA) and follow the readme to test the apk, the below results are accuired:

### Without CARRIER PRIVILEGES (Current)

- The App creates a custom device fingerprint to uniquely identify the users
- App bridge to android services and react native. 

### With CARRIER PRIVILEGES
    

## How to get CARRIER PRIVILEGES?

### Method 1: [Using Downloadable Test Profile](https://source.android.com/docs/core/connect/esim-test-profiles)

Using [eSIM Test Profiles](https://source.android.com/docs/core/connect/esim-test-profiles) which requires a test certificate issued by a GSMA CI.

This is the guide provided to create test certificate and how to get issued by GSMA CI.

The device downloading the test profiles must have a test certificate issued by a GSMA CI.

- eSIM profile download and SM-DP+ handshake
- eUICC secure element (access and security)
- LPA app bridge to android services and react native frontend
- Wallet creation and Smart contract deployment
- Blockchain transactions through LPA/LUI
- Unit tests

### Method 2: Alternative Private Vendors

[eSIM-as-a-service Solution Providers](https://www.gsma.com/solutions-and-impact/industry-services/device-services/gsma-esim-discovery) are alternates since some of them are providing eSIM bundles with flexible subscription plans, SDKs for development and testing.

<aside>
💡 In this scenario we will share an apk signature (SHA-1 or SHA-256) to include in our APK!

</aside>

## App (LPA)

The mobile application is being built using react native and eSIM android APIs.
Within this app the users’ are identified uniquely based on a custom fingerprint and with a user identifier we create a smart contract wallet.

<aside>
💡 Our current LPA is an react native mobile apk that allows users to manage their eSIM wallets.

</aside>. 

## LPA Features and Rules

### LPA Integrity:

Assurance that the LPA has not been compromised or affected. The assurance SHALL be provided to the various Remote SIM Provisioning entities to ensure that the LPA can be trusted to execute the actions requested.

Note: This could be linked with a certification process

### LPA Mode:

Defines the operational LPA Mode which is either LPA in the eUICC or in the Device.

<aside>
💡 In our case we always rely on the device mode.

</aside>

### LPA Proxy:

A component of the Device used as a proxy between an Operator authorised platform and the corresponding Profile to manage the Profile’s content.

<aside>
💡 We are not managing eSIM Profiles at this moment.

</aside>

### LPA Service :

The LPA services provide necessary access to the services and data required by the LPA functions for the following:

1. The Root SM-DS address.
2. The optionally stored default SM-DP+ address(es).
3. Facilitates the reception of the Bound Profile Package in transfer from the LPA.
4. Provides information regarding the installed Profiles and their Profile Metadata.
5. Provides Local Profile Management
6. Supports Remote Profile Management operations
7. Provides functions for the LPA to authenticate and interact with the SM-DS.
8. Ensures access to the EID is restricted to only the LPA.
9. **Profile Package Delivery:** Securely transmits and installs the Bound Profile Package to the eUICC


**<aside>**
**💡 Our long term goal is to create an open source blockchain powered eSIM which provides an LPA and leverages an open source RSP(Remote SIM Provisioning) and relies only on eUICC manufacturers, resulting in accessibility of wide range of application in the modern world and provides the users’ more services. And exceeds the number of services that are defined above, Our App currently identifies a user based on their unique device fingerprint.**

**</aside>**