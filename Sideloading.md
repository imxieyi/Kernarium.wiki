Andarium is not on the App Store. You install it yourself ("sideloading") with a signing tool and your Apple Account (or signing certificate). This page explains how, and what the memory warnings on Andarium's Welcome and Home screens mean.

## Requirements

- An iPhone or iPad with an **A14 chip or later** running **iOS 26 or later** (Andarium requires Metal 4; older A13 devices such as iPhone 11 cannot start the virtual machine even on iOS 26).
- About **1.3 GB** for the IPA download, plus at least **3 GB of free space** before starting Android for the first time (and more for Android apps and files).
- An Apple Account. A free account works, with the limits described below.

## Installing

The easiest way is to add the source to AltStore Classic or SideStore, so updates show up there:

```text
https://raw.githubusercontent.com/imxieyi/Kernarium/main/sideload/source.json
```

Or install the IPA from the [releases](https://github.com/imxieyi/Kernarium/releases) page by hand:

1. Download the `Andarium-<version>-<build>.ipa` file on your device.
2. Open AltStore Classic or SideStore, tap `+` in **My Apps**, and pick the IPA.

To update by hand, install the new IPA over the existing app using the **same Apple Account, bundle identifier, and signing tool**. Overwriting keeps your virtual machine.

With a free Apple Account, sideloaded apps expire after 7 days and must be refreshed in the tool you installed them with.

## The two memory capabilities

Andarium requests two iOS capabilities. Whether you receive them depends on your Apple Account type, your provisioning profile, and your signing tool.

| Capability | What it gives Andarium | Without it |
| --- | --- | --- |
| **Increased Memory Limit** | iOS lets Andarium use more of your device's physical memory. On devices where it takes effect (more than 4 GB of memory, such as iPhone 15 Pro Max), it also brings the full address space. | Android gets less memory, and iOS is more likely to close Andarium while Android runs. On devices with 4 GB of memory or less, iOS typically grants no extra memory from this capability (confirmed on iPad mini 6), so Andarium does not show a warning for it there. |
| **Extended Virtual Addressing** | A much larger virtual address space for the app. | On devices where iOS restricts the address space (for example iPad mini 6, or any device installed without Increased Memory Limit as well), Android still runs, but the virtual machine is limited to a smaller memory size (under 2 GB) and has less room to spare. Andarium shows a warning for it only when no memory size fits at all. It is worth enabling whenever your account and tool allow it. |

Andarium still lets you tap Start when a memory size fits. If you already created a virtual machine with more memory than the reduced limit allows, lower its memory under **Edit** before starting. If the device has too little address space for even the smallest size, the virtual machine cannot start until Extended Virtual Addressing is enabled.

## "Installed without ..." on Welcome and Home

From version 1.2, Andarium checks at launch what iOS actually gave the process. If a capability is missing and affects your device, Welcome and Home show a card naming it:

- **Installed without Increased Memory Limit**: shown whenever this capability is missing and affects your device.
- **Installed without Extended Virtual Addressing**: shown only when the device has no room for the virtual machine without it.

The card stays until Andarium is running with the capability (or, under LiveContainer, until LiveContainer itself has it). You can keep using Andarium meanwhile whenever a memory size fits.

## How to get the capabilities

Apple allows **Increased Memory Limit** on free Apple Accounts, but restricts **Extended Virtual Addressing** to paid **Apple Developer Program** (or Enterprise) accounts. Neither capability is enabled by default on a paid App ID — both must be enabled on the App ID / provisioning profile and kept by your signing tool. Android runs without Extended Virtual Addressing on most devices, but if you have a paid account, enable both.

| How you install | Increased Memory Limit | Extended Virtual Addressing |
| --- | --- | --- |
| **AltStore Classic 2.2 or later** (free Apple Account) | Kept automatically. | Not available on a free Apple Account. |
| **SideStore** (free Apple Account) | Dropped by default (open issue in SideStore as of 0.7.0). Workaround: enable **Increased Memory Limit** on Andarium's App ID with a helper such as [GetMoreRam](https://github.com/hugeBlack/GetMoreRam) or Xcode, then reinstall in SideStore. | Not available on a free Apple Account. |
| **Impactor** (formerly Plume Impactor) | Requested and kept (free or paid Apple Account). | Not available on a free Apple Account. With a paid account, depends on whether the tool and your App ID enable it. |
| **Sideloadly** | Not documented as kept automatically on free accounts (community reports indicate free installs drop it). With a paid Apple Developer Program account, Sideloadly supports custom app entitlements via its Patreon tier. | Not available on a free Apple Account. With a paid Apple Developer Program account, requires Sideloadly's Patreon custom-entitlements feature (or a profile/tool that preserves it). |
| **Feather** (paid `.p12` + `.mobileprovision` certificate; does not use free Apple Accounts) | Kept if included in your imported provisioning profile (check your certificate's entitlements in Feather). | Kept if included in your imported provisioning profile. |
| **Paid Apple Developer Program account** (general) | Supported: enable **Increased Memory Limit** on the App ID (`Certificates, Identifiers & Profiles` → `Identifiers`) and install with a tool that preserves it. | Supported: enable **Extended Virtual Addressing** on the App ID (`Certificates, Identifiers & Profiles` → `Identifiers`) and install with a tool that preserves it. |
| **Xcode** (building from source) | Already in `Andarium.entitlements`; works automatically with both a free Personal Team and a paid team. | Already in `Andarium.entitlements`; works automatically with a paid team. A free Personal Team cannot sign Extended Virtual Addressing (remove it from Signing & Capabilities to build with a free Personal Team). |
| **LiveContainer** | Andarium runs inside LiveContainer and inherits **LiveContainer's** capabilities (Andarium's own IPA entitlements are not applied). Stock `LiveContainer.ipa` requests Increased Memory Limit, so install or re-sign **LiveContainer itself** with a tool that keeps it (for example AltStore Classic 2.2+, Impactor, or SideStore + GetMoreRam on LiveContainer's App ID). | Stock `LiveContainer.ipa` does **not** request Extended Virtual Addressing. Reinstalling Andarium inside LiveContainer (or reinstalling stock LiveContainer with a paid account) will not add it unless LiveContainer itself is rebuilt or re-signed with Extended Virtual Addressing using a paid account or certificate. |

*Note on TrollStore:* TrollStore only supports iOS 14.0 beta 2 through 16.6.1, 16.7 RC, and 17.0, so it cannot be used on iOS 26 or later.

### Keeping your virtual machine when reinstalling

- **Same Apple Account, bundle ID, and tool** (for example after enabling a capability on the same App ID): install the IPA over the existing app without deleting it. Your virtual machine is kept.
- **Switching accounts, tools, or moving out of LiveContainer** (for example switching from a free Apple Account to a paid Apple Developer account, or from LiveContainer to a standalone install): the signing identity or container changes, so the new install will not share the old app's data. **Do not delete the old app** until you have backed up any files you want to keep from Android.

## JIT

JIT is optional. To use it, assign StikDebug's universal script to Andarium once in StikDebug, then open Andarium from StikDebug.

## Reporting a problem

From version 1.2, open the **Info** menu on Welcome or Home (or **Settings → Send feedback** while Android is running) and choose **Send feedback**. Pick your signing tool under **Installed with**. The message also says whether a memory capability is missing, which is usually what we need to help. Please mention whether your Apple Account is free or paid.
