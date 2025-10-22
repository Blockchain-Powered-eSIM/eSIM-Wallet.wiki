Remote SIM provisioning is a groundbreaking specification developed by the GSM Association (GSMA) that enables the remote activation of the subscriber identity module (SIM) embedded in various portable devices like smartphones, smartwatches, fitness bands, and tablets. This technology is part of the broader eSIM (embedded SIM) specification.

When a consumer select a telco plan to subscribe , the intent initiates this protocol, it creates an eSIM profile, manages and delivers to respective consumer device following with installation and activation.

<img width="937" alt="Screenshot 2024-10-14 at 9 10 32 PM" src="https://github.com/user-attachments/assets/b8b69571-2d4e-4e80-850a-b5e867434349">

---
> "**This new specification gives consumers the freedom to remotely connect devices, such as wearables, to a mobile network of their choice and continues to evolve the process of connecting new and innovative devices**"
                                                                             - *Alex Sinclair, Chief Technology Officer, GSMA.*
>
---
Besides the right of independent service providers to transmit commands of loading profiles to SIM-cards in the device has been amended and the possibility to store arrays of profiles in independent certified data centres (Subscriptions manager) has appeared.

**[**Smart Contract eSIM Wallet**](https://github.com/Blockchain-Powered-eSIM/smart-contract-suite) improves the distribution of eSIMs where a self custodial smart wallet is owned by the user and allowing them to purchase data plans and subscription from various providers with portable wallet where purchase transactions are settled [ethereum blockchain](https://ethereum.org/).**
---

## **Key Aspects of eSIM and RSP**

1. **Domains in eSIM:**
    - The eSIM structure is divided into three domains:
        - **Operator Profile Domain:** Manages the network operator's profile.
        - **Security Domain:** Ensures the security of the eSIM.
        - **Application Domain:** Handles applications running on the eSIM.
2. **eSIM Upgrade:**
    - Traditional SIM cards can be upgraded to eSIM using Android 9 eSIM APIs.
    - eSIMs can also be integrated into a System on Chip (SoC).
3. **GSMA Certification:**
    - Requires that the personalization packet is decoded within the chip, preventing the dumping of sensitive information like Ki, OPc, and 5G keys.
4. **Enterprise Ownership:**
    - The eSIM is owned by the enterprise, giving it control over security, applications, and operator profiles.

---
### **Core Components**

- **eUICC (embedded Universal Integrated Circuit Card):** The hardware component that stores and manages operator profiles.
- **LPA (Local Profile Assistant):** The software component on the device that manages eSIM profiles.
- **SM-DP+ (Subscription Manager Data Preparation +):** The server that prepares and manages eSIM profiles.
- **SM-DS (Subscription Manager Discovery Server):** The server that helps devices discover the SM-DP+ for profile download.
- **Certification Authority (CA):** To issue and manage X.509 certificates for secure communications.

---

### **Operation of Remote SIM Provisioning**

Remote provisioning on the host device is facilitated by the Local Profile Assistant (LPA), a software package compliant with the RSP specification.

### **Methods to Define Subscription Manager (SM) Address**

- **QR Code:** Scanned by the user to get the SM's address.
- **Manual Entry:** User manually inputs the SM's hostname or activation code.
- **Hard Coding:** SM address is pre-programmed into the device's firmware by the manufacturer.
- **Universal Discovery Service:** Provided by the GSMA for discovering SM addresses.

---

<img width="911" alt="Screenshot 2024-10-09 at 4 33 40 PM" src="https://github.com/user-attachments/assets/837164db-3ade-431b-a16f-53724a9b87b0">


### **Provisioning Steps**

1. **Certificate Validation:**
    - The LPA validates the X.509 certificate of the SM, ensuring it is issued by the GSMA Certificate Authority.
2. **Secure Channel Establishment:**
    - After validation, the LPA sets up a secure channel between the eUICC (embedded Universal Integrated Circuit Card) and the SM using challenge-response authentication.
3. **Profile Request:**
    - The LPA requests available carrier profiles for download. This can be done by submitting the activation code or using the eSIM ID (EID) of the eUICC.
4. **Profile Provisioning:**
    - The SM provides the requested carrier profile in an encrypted form that only the eUICC can decrypt and install, ensuring the security of the network authentication key.  

---
<img width="1223" alt="RSP, Interfaces" src="https://github.com/Blockchain-Powered-eSIM/eSIM-Wallet/assets/75042859/bee34b70-f86c-40c8-8e68-5c42cd408db7">
Existing RSP, Multiple Interactions between different entities for establishing secure communication.

## All Interfaces for Remote SIM Provisiong:

- **1) ES2+ `{ Operator ⇒ SM-DP+ }`**
    
    The ES2+ interface is used by the Operator to order Profiles for specific eUICCs as well as other administrative functions.
    
- **2) ESeu `{ End User ⇒ LUI }`**
    
    ESeu is the interface between the End User and the LUI.
    The ESeu interface is used to support the following requirements:
    - **ESeu1** [Void]
    - **ESeu2** [All Local Profile Management Operations of the LPA defined in Section
    4.11.3 SHALL be explicitly initiated or authorised by the End User or
    Device owner.]
    - **ESeu3** [The ESeu interface SHALL support the triggering and confirmation of the
    Profile download and installation operation and Local Profile Management
    Operations requested by the End User.]
    
- **3) ES6 `{ Operator ⇒ eUICC }`**
    
    The ES6 interface is used by the Operator for the management of Operator services via
    OTA services
    
- **4) ES6 `{ Operator ⇒ eUICC }`**
    
    The ES6 interface is used by the Operator for the management of Operator services via
    OTA services
    
- **5) ES8+ `{ SM-DP+ ⇒ eUICC }`**
    
    The ES8+ interface provides a secure end-to-end channel between the SM-DP+ and the
    eUICC for the administration of the ISD-P and the associated Profile during download and
    installation.
    
- **6) ES12 `{ SM-DP+ ⇒ SM-DS }`**
    
    The ES12 interface allows the SM-DP+ to register Event Records with the SM-DS and to
    delete its Event Records.
    
- **7) ES11 `{ LDS ⇒ SM-DS }`**
    
    The ES11 interface allows the LDS to retrieve Event Records for the respective eUICC
    
- **8) ESeum `{ EUM ⇒ eUICC }`**
    
    ESeum is the interface between the EUM and the eUICC. Out Of Scope
    
- **9) ES10a `{ LDS ⇒ LPA-Services }`**
    
    The ES10a interface is used by the LPA in the Device to get the configured addresses from
    the eUICC for Root SM-DS, and optionally the default SM-DP+(s).
    
- **10) ES10b `{ LPD ⇒ LPA-Services }`**
    
    The ES10b interface is used by the LPD in the Device and the LPA services to transfer a
    Bound Profile Package to the eUICC.
    
- **11) ES10c `{ LUI ⇒ LPA-Services }`**
    
    The ES10c interface is used
    • between the LUI in the Device and the LPA services for Local Profile Management by
    the End User.
    • between the LPR in the Device and the LPA services to retrieve Metadata that would
    be needed for Profile content management through LPA Proxy.
    
- **12) ES15 `{ SM-DS ⇒ SM-DS }`**
    
    In the case of deployments with cascaded SM-DSs, the ES15 interface is used to connect
    the SM-DSs.
    

> **Device – SM-DP+ (Established Connection)**. 
*This connection will be provided either by:  
• An internet connectivity available or provided on the same Device where the LPA resides or, 
• An internet connection shared from another Device via a local go-between connection*
> 

> **General Interface Requirements** 
**INT1** : *All interfaces from the eUICC SHALL indicate the eSVN*. 
**INT2** : *The behaviour of all interfaces SHALL support the indicated eSVN*. 
**INT3** : *The SM-DP+ and SM-DS SHALL use the capabilities indicated by the eUICC
to determine its response to the eUICC*. 
**INT4** : *All communicating entities involved in Remote SIM Provisioning SHALL be
mutually authenticated. The Device and the eUICC are considered as one
entity in this context.*
> 

- **13) ES20 `{ (D)PCMP ⇒ LPR }`**
    
    The ES20 interface is used by the PCMP or DPCMP to manage Profile contents through the
    use of the LPA as a proxy.
    
- **14) ES25 `{ LUI in the eUICC ⇒ UIMe }`**
    
    The ES25 interface is used between the LUI in the eUICC and the UIMe to transfer End
    User related interaction.
    This interface uses one of the following options:
    • The LUI uses CAT commands (e.g. CAT menu navigation) as defined in ETSI TS
    102 223 and the UIMe is the CAT interpreter. Besides the support of these
    commands, there are no additional requirements for the UIMe.
    • The LUI uses SCWS as defined by OMA SpecWorks and the UIMe is a browser.
    Besides the support of these commands, there are no additional requirements for the
    UIMe.
    • The LUI uses a limited set of specific CAT Envelopes and the UIMe is a tailored
    application.
    
    **ES25** **REQ1** : If the LUI in the eUICC uses specific CAT Envelopes defined in SGP.22, then the UIMe SHALL fulfil the requirements related to the LUI.
    
- **15) ES21 `{ Device Application ⇒ LPR }`**
    
    The ES21 interface is used for exchanges between the LPR and a Device Application to
    trigger from the Device Application, a Profile content management session between a
    (D)PCMP and a Profile, or to send Notifications to the Device Application.
    
- **16) ES22 `{ Device Application ⇒ LPA }`**
    
    The ES22 interface is an LPA API used for exchanges between the LPA and a Device
    Application
    
- **17) ESaa `{ LPR ⇒ eUICC }`**
    
    The ESaa interface is used between the LPR in the Device and the Profile of the eUICC for
    Profile content management through the use of the LPA as a proxy.
    
- **18) ESosup `{ eUICC ⇒ eUICC OS Manager }`**
    
    The eUICC OS Manager communicates with the eUICC through the ESosup interface. The
    ESosup interface delivers to the eUICC the commands to perform the eUICC OS Update.
    The implementation of the eUICC OS Manager and the ESosup are out of the scope of this
    specification.
    
- **19) ESoem `{ OEM ⇒ eUICC OS Manager }`**
    
    ESoem is the interface betweem OEM and the eUICC OS Manager. This interface can be
    used to receive the eUICC OS Update package(s) from the OEM and to dispatch it to the
    eUICC OS Manager in charge of the eUICC OS Update. The implementation of this interface
    is out of the scope of this specification but it has to deliver, together with the eUICC OS
    Update package(s), a minimum set of information.
    
- **20) ESapp `{ Device Application ⇒ Operator }`**
    
    The ESapp interface is used for exchanges between a Device Application and the Operator.
    The exchanges are triggered by the Device Application.
    GSMA PRD Specification TS.43 [54] is an example for the protocol to use on the ESapp
    interface.
    
- **21) Esci `{ CI ⇒ SM-DP+/SM-DS/EUM }`**
    
    ESci is the interface between the CI and the SM-DP+ / the SM-DS / the EUM, used by the
    SM-DP+, SM-DS and EUM to request a certificate and to retrieve the certificate revocation
    status.
    Out of scope.

---


# [OpenRSP](https://github.com/Blockchain-Powered-eSIM/OpenRSP)

> *As we can see that the current mechanism revolves around signing and exchanging keys/certificates between the device and the mobile network operator (MNO). These keys and certificates are used to verify the authenticity of the device and establish a secure and encrypted connection.
And the security relies on trusted parties, The device manufacturers here play a crucial role along with OS to make sure not reveal eSIM profile.
This also makes the environment restricted and later a closed industry.*
> 
> 
> **Taking the challenge of creating an open-source Remote SIM Provisioning (RSP) system for the modern digital world with secure by design and truly trustless approach.**
>

_Our motivation is to build an **Open Source RSP** (OpenRSP), providing open ways to different parties to collaborate for better and more privacy focused system adhering the principle of "Security by Design" that guides the development of trustworthy systems.
Thinking with the motivation of improving the auth for eSIMs proving its validity or users' proving eSIM profile ownership to network providers without revealing private credentials and by utilising its core components we can do more than just communicate._