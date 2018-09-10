### Pinned CPUs and Hugepages are added to a Virtual Machine via a flavor

#### Create flavor via CLI
```
source /etc/kolla/admin-openrc.sh
openstack image list
openstack flavor create --id image-uuid --ram 2048 -vcpus 16 -disk 10 flavor-name
openstack flavor list
openstack flavor set flavor-uuid --property hw:cpu_policy=dedicated --property hw:cpu_thread_policy=isolate --property hw:mem_page_size=large
openstack flavor show flavor_uuid
```

* Get your admin credentials
* List the available images
* Create a flavor based on *_image-uuid_* with 2 Gig of RAM, 16 vcpus and 10 Gig of disk space and named *_flavor-name_*
* List flavors and make sure your flavor is there
* Add add cpu pinning and large page metadata to *_flavor-uuid_*
* Verify that your flavor was created with the correct metadata
* Now launch your instance based on your new flavor

#### Create flavor via Horizon
1. In Horizon on the Admin project, navigate to Admin/Compute/Flavors and click Create Flavor
2. Create Flavor as normal
3. Once created, pull down the menu on the Modify button and click Update Metadata
4. In Available Metadata, expand CPU Pinning
5. Add 'CPU Pinning Policy' to Existing Metadata and in hw:cpu_policy select 'dedicated'
6. Add 'CPU Thread Pinning Policy' to Existing Metadata and in hw:cpu_thread_policy select 'isolate'
7. For Hugepages, expand Guest Memory Backing in Available Metadata
8. Add 'Size of Memory Pages' to Existing Metadata and in hw:mem_page_size type 'large' 

![flavordata](https://user-images.githubusercontent.com/37227347/45246457-9cdc1700-b2be-11e8-83cf-a12ed04f42b5.jpg)

### If the VM is already created
1. On the Admin project, navigate to Admin/Compute/Instances and create a Snapshot of the VM
2. Edit the Flavor metadata as above
3. Delete the old VM and launch a fresh instance of the VM from the Snapshot
