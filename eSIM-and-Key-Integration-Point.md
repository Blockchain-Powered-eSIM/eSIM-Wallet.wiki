Welcome to the eSIM wiki!  
_This wiki is documented with the motivation of breaking down eSIM technology and key integration point for building an eSIM wallet for everyone to easily understand._

An **eSIM**(**embedded-SIM**) is a form of programmable [SIM card](https://en.wikipedia.org/wiki/SIM_card) that is embedded directly into a device.

<img width="343" alt="Screenshot 2024-04-21 at 7 51 24 AM" src="https://github.com/Blockchain-Powered-eSIM/LPA/assets/75042859/06fbc23c-ae9b-4edd-9814-d5f2b29eae21">

eSIM OTA(Over-The-Air) allows cellular operators to upload their SIM profile and to issue control commands to supporting devices and eSIMs embedded in smartphones and IoT devices. This enables remote life cycle management of the eSIM from its activation by a new user, through upgrades and updates, until the eSIM is canceled.

The eSIM standard was first released in 2016, since that point, eSIM has begun to replace physical SIM in domains including cellular telephony. Since 2010, the GSMA had been discussing the possibility of a software-based SIM.

## The overall eSIM Service can be divided into three categories:

1. LPA (**Local Profile Assistant**),
2. RSP (**Remote SIM Provisioning**),
3. eUICC (**Embedded Universal Integrated Circuit Card**). 

To avoid any confusion, suggesting the following way of looking at the definition, 
### eSIM, the whole service ecosystem:
 
1. **SIM Profiles(access and managed in LPA)**

2. **RSP(creation, generation, management and the protection of resulting Profiles)**

3. **eUICC(used to store and manage sensitive data and allows RSP)**

## eUICC
The UICC Chip embedded onto device is called eUICC in the eSIM Technology and it’s components.

<img width="492" alt="Screenshot 2024-04-21 at 7 51 58 AM" src="https://github.com/Blockchain-Powered-eSIM/LPA/assets/75042859/2d68baa4-1e15-42cd-87fe-20a6dcf583d8">. 

## RSP
Creation, generation, management and the protection of resulting Profiles is accomplished within RSP layer ,  
**SM-DS and SM-DP+** _are responsible for operations_ and  
_Secure handshakes_ are being made with **multiple entities**(depending on the architecture)_for verification of generated certificate_ for different access purposes.

<img width="1219" alt="Screenshot 2024-04-21 at 8 26 26 AM" src="https://github.com/Blockchain-Powered-eSIM/LPA/assets/75042859/fa571b94-88af-4b2e-a2ae-724108787c8d">. 

## LPA
A functional element in the Device that provides the LPD, LDS and LUI features. Management of the profiles on the eSIM is generally done by the LPA, as it serves as a bridge between the SM-DP+ and the eUICC chip.  
<img width="343" alt="Screenshot 2024-04-21 at 8 43 14 AM" src="https://github.com/Blockchain-Powered-eSIM/LPA/assets/75042859/0584af41-9675-499c-addb-209678f134f3">.  

Besides the logic of calling `EuiccCardManager` and talking to eUICC, LPA apps must implement the following:

- SM-DP+ client talking to SM-DP+ server to authenticate and download profiles
- [Optional] SM-DS to get more potential downloadable profiles
- Notification handling to send notifications to the server to update the profile state
- [Optional] Slots management including switching between eSIM and pSIM logic. This is optional if the phone only has an eSIM chip.
- eSIM OTA

Although more than one LPA app can be present in an Android phone, only one LPA can be selected to be the actual working LPA based on the priority defined in the `AndroidManifest.xml` file of each app.  

## LPA Rules and Guidance

### LPA Integrity:

Assurance that the LPA has not been compromised or affected. The assurance SHALL be provided to the various Remote SIM Provisioning entities to ensure that the LPA can be trusted to execute the actions requested.

Note: This process is linked with a certification process.

### LPA Mode:

Defines the operational LPA Mode which is either LPA in the eUICC or in the Device.

<aside>
💡 In our case we always rely on the device mode.

</aside>

### LPA Proxy:

A component of the Device used as a proxy between an Operator authorised platform and the corresponding Profile to manage the Profile’s content.

<aside>
💡 The management of eSIM Profile's content w.r.t providers are managed off chain.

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

# Key Integration Point for building an eSIM Wallet

We are interacting with the hardware layer of eSIM, the **eUICC Chip** where the EID, a unique identifier for the eUICC (embedded SIM card) hardware module in a device.
“**One Mobile Device Holds Only One EID”** 

- The EID is a 32-digit number that is encoded into the eSIM during manufacturing and globally unique identifier that is assigned by the eUICC manufacturer and cannot be modified.
- The EID can be used to identify and manage subscriptions on the eUICC, for example, to download or switch between subscriptions. 

### History of EID Issuance:

- The EID was developed to provide a unique identifier for eUICCs, not linked to service subscriptions.
- Originally, the format of EID was based on the Integrated Circuit Card Identifier (ICCID) structure.
- The ICCID, defined by the ITU-T recommendation E.118, serves as a Primary Account Number (PAN).
- However, the EID serves a different purpose than a PAN and thus has different administration rules.
- In 2019, the GSMA was tasked by industry stakeholders to oversee the administration of EID.

### Why EID?
- It is _unique_, it is _something you have_ and _it's security is backed by hardware._  
**It ties the user identity to the device hardware they own as an implicit two factor security.**

**Using EID, we will be creating smart contract wallet for end users' that can be easily managed in our LPA for better UX.**

### eSIM flow diagram with LPA, RSP and eUICC, without interface and later Application flow
![Screenshot 2024-04-05 at 8 43 59 AM](https://github.com/Blockchain-Powered-eSIM/LPA/assets/75042859/a416c6ee-07d3-4e70-8eb4-9c78429e142f)

- Access requests that is being made in the whole system
- Integration Point(Right behind AUTH LAYER(vertically))
- Key Functionality
- Integration flow chart of EID, LPA, and SM-DP+ credentials for cryptographic wallet creation.

## References:

- [GSMA eSIM Whitepaper](https://www.gsma.com/esim/wp-content/uploads/2018/12/esim-whitepaper.pdf)
- [Blockchain Powered eSIM First Draft](https://github.com/ArpitxGit/Blockchain-Powered-eSIM/wiki)
- [Android Making an LPA App](https://source.android.com/docs/core/connect/esim-overview#making_an_lpa_app)
- [OpenEUICC](https://gitea.angry.im/PeterCxy/OpenEUICC)
- [EID Definition and Assignment Process Version 1.0](https://www.gsma.com/esim/wp-content/uploads/2020/07/SGP.29-1.0.pdf)
- [GSMA eUICC PKI Certificate Policy Version 2.1](https://www.gsma.com/esim/wp-content/uploads/2021/02/SGP.14-v2.1.pdf)
- **[Carrier privileges](https://source.android.com/docs/core/connect/esim-overview#carrier-privileges)**
- [eSIM Remote Provisioning Architecture Version 1.1](https://www.gsma.com/iot/wp-content/uploads/2014/01/1.-GSMA-Embedded-SIM-Remote-Provisioning-Architecture-Version-1.1.pdf)
- [IMEI Database](https://imeidb.gsma.com/imei/index#)
- **[WHAT IS SM-DP+ ADDRESS? UNDERSTANDING ITS ROLE IN ESIM ACTIVATION](https://www.notion.so/Milestone-1-c3b18fc0005c42e5a63ab32db6a02cdd?pvs=21)**
- [Generic eUICC Test Profile for Device Testing Version 2.0](https://www.gsma.com/newsroom/wp-content/uploads//TS.48-v2.0.pdf)
- [SGP.26 RSP Test Certificates definitions Version 1.4](https://www.gsma.com/esim/wp-content/uploads/2020/07/SGP.26-v1.4.pdf)
- [RSP Architecture SGP.21 V3.1 1/Dec/23](https://www.gsma.com/esim/wp-content/uploads/2023/12/SGP.21-V3.1.pdf)

**💡 Our long term goal is to create an open source blockchain powered eSIM which provides an LPA and leverages an open source RSP(Remote SIM Provisioning) and relies only on eUICC manufacturers, resulting in accessibility of wide range of application and allowing more open ways to different parties to collaborate in the modern world and provides the users’ more services. And exceeds the number of services that are defined above.**

_Look forward for specific wiki if you are interested in learning more about any components._