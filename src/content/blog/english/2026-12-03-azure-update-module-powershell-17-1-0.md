---
title: "PowerShell Azure module updated to version 17.1.0"
meta_title: ""
description: ""
date: 2026-12-03T10:00:00-05:00
image: "/images/blog/azure/azure_update_module_powershell_17_1_0_thumbnail.png"
categories: ["Azure"]
author: "Maxime Hiez"
tags: ["Module", "Update", "PowerShell"]
draft: false
---
---

##### Introduction
Microsoft recently published the new version 17.1.0 of the PowerShell module for Microsoft Azure.

---

##### Installation
You can check the installed module version via the following PowerShell command :
```powershell
Get-InstalledModule -Name "Az*"
```

You can install the Az module via the following PowerShell command :
```powershell
Install-Module -Name Az
```

You can update the Az module via the following PowerShell command :
```powershell
Update-Module Az -Force
```

---

##### What's new ?
Version 17.1.0 includes the following updates :

**<u>Az.Aks</u>**
- Fixed *Get-AzAksCluster -Id* ignoring the subscription embedded in the resource ID and using the current context subscription instead.
    - The cmdlet now correctly uses the subscription from the provided resource ID.
    - Fixed issue [#29928].
<br/><br/>

**<u>Az.Batch</u>**
- Changed *New-AzBatchApplicationPackage* to attempt cleanup after a failed upload only if the version was not found before the create or update request and the later read shows it *Pending* with the same non-blank ETag. Another upload of the same version can still race with the delete.
- Fixed *New-AzBatchComputeNodeUser* and *Set-AzBatchComputeNodeUser* sending the expiry time 0001-01-01 when *-ExpiryTime* isn't specified. They now omit *expiryTime* when it isn't specified, so the service default applies.
- Fixed *Get-AzBatchSupportedVirtualMachineSku -MaxResultCount* returning every VM size. It now returns at most that many.
- Fixed *New-AzBatchPool*, *Set-AzBatchPool*, *New-AzBatchTask* and other cmdlets failing with *Object reference not set to an instance of an object* when an environment setting has no value.
- Fixed *Set-AzBatchPool*, *New-AzBatchTask* and other cmdlets dropping the identity reference of resource files, which nodes use to download the files from Azure Storage.
- Fixed *New-AzBatchPool*, *New-AzBatchTask*, *New-AzBatchJob* and other cmdlets sending an empty bind mount list, which mounts no folders into the container, when *ContainerHostBatchBindMounts* of a *PSTaskContainerSettings* object was set or changed after the object was created.
- Started moving Az.Batch from *Microsoft.Azure.Batch* (Track 1) to *Azure.Compute.Batch* (Track 2). No cmdlet uses the new SDK yet.
    - Added *Azure.Compute.Batch* 1.0.0 as a dependency.
    - Added a conversion that shows *Azure.Compute.Batch* errors the same way as today's errors.
    - Added helpers that keep *-MaxCount*, *-Select* and *-Expand* working the same way with *Azure.Compute.Batch*.
    - Added workarounds for three *Azure.Compute.Batch* 1.0.0 issues until a newer version fixes them : counts and sizes the service sends as numbers, registry server addresses, and VM extension settings that aren't text.
    - Added the mapping between *Azure.Compute.Batch* and the PS objects that several cmdlets share (start task, resource files, user identity, container settings, application packages, metadata).
    - Added reading statistics in full precision : *Azure.Compute.Batch* 1.0.0 keeps only about 7 digits of 16 statistics values.
<br/><br/>

**<u>Az.Network</u>**
- Added load balancer configuration for managed NVAs in hubs and VNets and individual Permanent Internet Ingress rules.
    - Added *New-AzNetworkVirtualApplianceLoadBalancerConfiguration* and *-LoadBalancerConfiguration* on NVA creation/update and ingress rule builders.
    - Supports Default, SourceIP, and SourceIPProtocol distribution with idle timeouts from 4 to 100 minutes.
    - Omitting configuration on NVA update resets existing settings to Default distribution and a 5-minute timeout, matching REST PUT semantics.
- Upgraded Network SDK to API version *2026-05-01*.
<br/><br/>

**<u>Az.RecoveryServices</u>**
- Updated Az.RecoveryServices.SiteRecovery to use API version *2026-11-01*.
- Added Confidential VM (CVM) support for Azure-to-Azure replication, including per-disk encryption settings and failover identity configuration.
<br/><br/>

**<u>Az.Websites</u>**
- CodeQL scan rules ignored.

---

##### Conclusion
Go update your Azure PowerShell module to benefit from the latest updates and possible configurations.

---

##### Sources
[PowerShell Gallery](https://www.powershellgallery.com/packages/Az/17.1.0)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.