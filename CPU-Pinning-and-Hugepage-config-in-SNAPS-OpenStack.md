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

* Source admin credentials
* List available images
* Create new flavor based on *_image-uuid_* with: 2 gig ram, 16 vcpus, 10 gig of disk, with name *_flavor-name_*
* List flavors and verify *_flavor-name_* is present, note *_flavor-uuid_* for next step
* Add cpu pinning and large page metadata to *_flavor-uuid_*
* Verify *_flavor-name_* was created with correct metadata
* Launch a new VM instance based on *_flavor-name_*

#### Create flavor via Horizon
1. In Horizon on the Admin project, navigate to Admin/Compute/Flavors and click Create Flavor
2. Create Flavor as normal
3. Once created, pull down the menu on the Modify button and click Update Metadata
4. In Available Metadata, expand CPU Pinning
5. Add 'CPU Pinning Policy' to Existing Metadata and in hw:cpu_policy select 'dedicated'
6. Add 'CPU Thread Pinning Policy' to Existing Metadata and in hw:cpu_thread_policy select 'isolate'
7. For Hugepages, expand Guest Memory Backing in Available Metadata
8. Add 'Size of Memory Pages' to Existing Metadata and in hw:mem_page_size type 'large' 

### Adding flavor metadata in Horizon
 
![flavordata](https://user-images.githubusercontent.com/37227347/45246457-9cdc1700-b2be-11e8-83cf-a12ed04f42b5.jpg)

### If the VM is already created
1. On the Admin project, navigate to Admin/Compute/Instances and create a Snapshot of the VM
2. Edit Flavor metadata as above, either via Horizon or CLI
3. Delete current VM and launch a fresh instance of the VM from the Snapshot

To delete or modify metadata properties see reference:
https://docs.openstack.org/python-openstackclient/latest/cli/command-objects/flavor.html