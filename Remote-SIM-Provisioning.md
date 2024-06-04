Remote SIM provisioning is a groundbreaking specification developed by the GSM Association (GSMA) that enables the remote activation of the subscriber identity module (SIM) embedded in various portable devices like smartphones, smartwatches, fitness bands, and tablets. This technology is part of the broader eSIM (embedded SIM) specification.

---

### **Key Aspects of eSIM and RSP**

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

### **Operation of Remote SIM Provisioning**

Remote provisioning on the host device is facilitated by the Local Profile Assistant (LPA), a software package compliant with the RSP specification.

### **Methods to Define Subscription Manager (SM) Address**

- **QR Code:** Scanned by the user to get the SM's address.
- **Manual Entry:** User manually inputs the SM's hostname or activation code.
- **Hard Coding:** SM address is pre-programmed into the device's firmware by the manufacturer.
- **Universal Discovery Service:** Provided by the GSMA for discovering SM addresses.

---

### **Provisioning Steps**

1. **Certificate Validation:**
    - The LPA validates the X.509 certificate of the SM, ensuring it is issued by the GSMA Certificate Authority.
2. **Secure Channel Establishment:**
    - After validation, the LPA sets up a secure channel between the eUICC (embedded Universal Integrated Circuit Card) and the SM using challenge-response authentication.
3. **Profile Request:**
    - The LPA requests available carrier profiles for download. This can be done by submitting the activation code or using the eSIM ID (EID) of the eUICC.
4. **Profile Provisioning:**
    - The SM provides the requested carrier profile in an encrypted form that only the eUICC can decrypt and install, ensuring the security of the network authentication key.