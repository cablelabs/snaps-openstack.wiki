## CPU pinning and hugepage support in SNAPS OpenStack

### Pinned CPUs and Hugepage support are added to a virtual machine via a flavor
1. In Horizon on the Admin project, navigate to Admin/Compute/Flavors and click Create Flavor
2. Create Flavor as normal
3. Once created, pull down the menu on the Modify button and click Update Metadata
4. In Available Metadata, expand CPU Pinning
5. Add 'CPU Pinning Policy' to Existing Metadata and in hw:cpu_policy select 'dedicated'
6. Add 'CPU Thread Pinning Policy' to Existing Metadata and in hw:cpu_thread_policy select 'isolate'
7. For Hugepages, expand Guest Memory Backing in Available Metadata
8. Add 'Size of Memory Pages' to Existing Metadata and in hw:mem_page_size type 'large' 

![[Click for Example|https://github.com/cablelabs/snaps-openstack/issues/197#issue-358066884]]

### If the VM is already created
1. On the Admin project, navigate to Admin/Compute/Instances and create a Snapshot of the VM
2. Edit the Flavor metadata as above
3. Delete the old VM and launch a fresh instance of the VM from the Snapshot
