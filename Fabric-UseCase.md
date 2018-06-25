# List of UseCases 

1. Discovering the underlay  ( Brownfield - on boarding ) 

            a. Creating a fabric ( Creating Namespace ) - IPV4, ASN, CREDs

            b. Onboarding  - Discovers all the interfaces in the underlay devices 

2. Defining BMS ( Adding Servers to the infra ) 

3. Defining an overlay

             a. Creating BMS instances 

             b. Defining the role of the node - LEAF 
 
             C. Updating the LEAF /TOR switch configuration with the Virtual Network the BMS belongs to, 

             d. Associating the LEAF /TOR switch configuration with the CSN node 

             e. Above b, c, & d - results in extending VLANs to the TOR. 

4. Leanring existing BMS workload IPs

5. Issuing / Assigning new IPs to new BMS workloads 

6. pinging between BMS2 and BMS4 ( L2 - EVPN Type 2)  

7. pinging between BMS2 and BMS4  ( L3) 

8. Applying Security Groups to BMS interface 

9. Edge/Leaf software upgrade 

10. BMS - LCM 





# Extending VLAN to a ToR: 

## Topology 

![](https://github.com/kratna888/OVS_Contrail/blob/master/Screen%20Shot%202018-06-12%20at%209.31.11%20PM.png)

### Configuration 


# Automating Cloud (AWS) vPC creation:
## Topology 
### Configuration

# Discovery of a brownfield DC (Underlay only):
## Topology 
### Configuration

# Edge routed mode (VXLAN routing on leaf): 
## Topology 
### Configuration

# Edge/leaf software upgrade:
## Topology 
### Configuration