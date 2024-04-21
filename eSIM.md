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

An app to be called a LPA there are [certain criteria](https://source.android.com/docs/core/connect/esim-euicc-api) to be met: 

Besides the logic of calling `EuiccCardManager` and talking to eUICC, LPA apps must implement the following:

- SM-DP+ client talking to SM-DP+ server to authenticate and download profiles
- [Optional] SM-DS to get more potential downloadable profiles
- Notification handling to send notifications to the server to update the profile state
- [Optional] Slots management including switching between eSIM and pSIM logic. This is optional if the phone only has an eSIM chip.
- eSIM OTA

Although more than one LPA app can be present in an Android phone, only one LPA can be selected to be the actual working LPA based on the priority defined in the `AndroidManifest.xml` file of each app.  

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

**Using EID, we will be creating smart contract wallet for end users' that can be easily managed in our LPA for better UX.**

### eSIM flow diagram with LPA, RSP and eUICC, without interface and later Application flow
![Screenshot 2024-04-05 at 8 43 59 AM](https://github.com/Blockchain-Powered-eSIM/LPA/assets/75042859/a416c6ee-07d3-4e70-8eb4-9c78429e142f)


## _Look forward for specific wiki if you are interested in learning more about any components._