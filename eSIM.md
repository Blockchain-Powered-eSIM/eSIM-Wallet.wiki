Welcome to the eSIM wiki!  
_This wiki is documented with the motivation of breaking down eSIM technology for everyone to understand._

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
An app to be called a LPA there are certain criteria to be met.  

#### _Look forward for specific wiki if you are interested in learning more about any components._