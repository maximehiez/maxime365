---
title: "PowerShell Teams module updated to version 8.1.0"
meta_title: ""
description: ""
date: 2026-12-18T10:00:00-05:00
image: "/images/blog/teams/teams_update_module_powershell_8_1_0_thumbnail.png"
categories: ["Teams"]
author: "Maxime Hiez"
tags: ["Module", "Update", "PowerShell"]
draft: false
---
---

##### Introduction
Microsoft recently released the new version 8.1.0 of the PowerShell module for Microsoft Teams.

---

##### Installation
You can check the version of the installed module via the following PowerShell command :
```powershell
Get-InstalledModule -Name "MicrosoftTeams"
```

You can install the MicrosoftTeams module via the following PowerShell command :
```powershell
Install-Module -Name MicrosoftTeams
```

You can update the MicrosoftTeams module via the following PowerShell command :
```powershell
Update-Module MicrosoftTeams
```

---

##### What's new ?
Version 8.1.0 includes the following updates :

- Removes the deprecated *Statistics* attribute from the output of *Get-CsCallQueue* cmdlet.
- Improves sign-in troubleshooting with additional details in verbose output.
- Adds *FileTypeBlockList* and *FileTypeCustomizationSetting* parameters to *[Get|Set]-CsTeamsMessagingConfiguration* cmdlets.
- Adds *KnowledgeGenerationMeetingTypes*, *TranscriptionWithMeetingAI* and *MeetingAI* parameters to *[New|Set]-CsTeamsMeetingPolicy* cmdlets.
- Adds *BrandedDisplayName*, *EnableChatBackground*, *ChatBackgroundImageLightUri*, *ChatBackgroundImageDarkUri*, *ChatBackgroundImageAlignment*, *DisableOriginalReactions* and *EnableMeetingOptionsBrandedReactionsOverride* parameters to *[New|Set]-CsTeamsMeetingBrandingPolicy* cmdlets.
- Adds the *InviteWithReplaces* parameter to *[New|Set]-CsOnlinePSTNGateway* cmdlets. The configured value is available in *Get-CsOnlinePSTNGateway* output. Administrators can follow the Session Border Controller's advertised support, always enable support, or disable support for call transfer scenarios that use SIP INVITE requests containing a Replaces header.
- Adds *EnableWorkIQTranscriptAccess* parameter to *Set-CsTeamsMeetingConfiguration* cmdlet.
- Releases *New-CsPhoneNumberUsageChangeOrder* cmdlet.

---

##### Conclusion
Go update your Teams module for PowerShell to benefit from the latest updates and possible configurations.

---

##### Sources
[Microsoft Learn - Release notes](https://learn.microsoft.com/en-us/MicrosoftTeams/teams-powershell-release-notes)

[PowerShell Gallery](https://www.powershellgallery.com/packages/MicrosoftTeams/8.1.0)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.