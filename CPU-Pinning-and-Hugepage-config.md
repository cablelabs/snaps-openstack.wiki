# CPU pinning and hugepage support in SNAPS OpenStack

Pinned CPUs and Hugepage support are added to a virtual machine via a flavor.
In Horizon on the Admin project, navigate to Admin/Compute/Flavors and click Create Flavor
Create Flavor as normal
Once created, pull down the menu on the Modify button and click Update Metadata
In Available Metadata, expand CPU Pinning
Add hw:cpu_policy to Existing Metadata and select 'dedicated'
Add hw:cpu_thread_policy to Existing Metadata and select 'isolate'
For Hugepages, expand Guest Memory Backing in Available Metadata
Add Size of Memory Pages 