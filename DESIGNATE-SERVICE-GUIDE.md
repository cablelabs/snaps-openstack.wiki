**DESIGNATE SERVICE GUIDE**



**Create DNS Zone**

![Create DNS Zone](images/Create_DNS_Zone.jpg)




**DNS ZONES:**

![Zones](images/DNS_Zones.jpg)




**list Openstack networks.**

![Network list](images/OpenStack_network.jpg)







**Update private network with dns as shown:**

![Create private network with dns as shown](images/Private_Network_with_DNS.jpg)





**Create an instance on the updated private network and associate a floating ip to it.**

![Instance creation](images/Instance_creation.jpg)





**Check the DNS Record Set. It will show an entry for private-vm.testzone.example.com**

![Check DNS records](images/Check_DNS_records.jpg)






**Check Floating IP**

![check floating IP](images/Check_Floating_IP.jpg)





**Query instance DNS information to Designate dns_interface IP address:**

dig +short -p 5354 @<DNS_INTERFACE_IP> private-vm.testzone.example.com. A

![dns information](images/DNS_information.jpg)




**Run a DNS test, pointing to localhost as the DNS server, as this is where the DNSaaS service actually runs. This example attempts to resolve private-vm.testzone.example.com:**

![dns information](images/DNS_information1.jpg)






**Check the reverse DNS configuration:**


![Reverse DNS configuration](images/Reverse_DNS_Configuration.jpg)





**Reference Links:**
           
          https://docs.openstack.org/kolla-ansible/queens/reference/designate-guide.html
         
          https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/10/html-single/dns-as-a-service_guide/index


