### 🔧 Incident — Incorrect VLAN Assignment Causing DHCP Issue

**Issue:**  
A device was unable to communicate with the correct network and received an incorrect IP address.

**Detection:**  
- Ping to default gateway failed  
- Observed IP address was in the wrong subnet  

**Investigation:**  
- Checked VLAN configuration using: sh vlan brief

- Identified that the switch port was assigned to the wrong VLAN  

**Root Cause:**  
The device was placed in the incorrect VLAN, causing it to receive an IP address from the wrong DHCP scope.

**Resolution:**  
- Reassigned the switch port to the correct VLAN:

- Renewed the IP address on the device:


**Validation:**  
- Device received correct IP address  
- Successful ping to default gateway confirmed connectivity restored  

**Key Takeaway:**  
This incident reinforced the relationship between VLAN segmentation and DHCP scope assignment, highlighting how Layer 2 misconfigurations can impact Layer 3 connectivity.
