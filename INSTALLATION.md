## [Français](INSTALLATION.fr.md) · English

# Installing StackingForge

Thank you for your interest in StackingForge!

This guide explains how to download, install and launch StackingForge on Windows, including the procedures to follow when Windows security features prevent the application from running.

## 1. System requirements

### Operating system
- Windows 10 or Windows 11 (64-bit).

### Memory (RAM)
- **Minimum: 8 GB**
- **Recommended: 16 GB or more**

Additional memory is recommended when working with large image stacks, particularly high-resolution photographs.

### Disk space
- Sufficient space for the application.
- Additional space for source photographs, processing results and temporary files generated during image processing.

An SSD is recommended for a smoother experience when working with large image stacks.

## 2. Download StackingForge

Download your preferred version from the official GitHub Releases section:

[**Download StackingForge – Releases**](https://github.com/Jefyll/StackingForge-Public/releases)

Always use files distributed through the repository's official releases.

If the download is provided as a ZIP archive:

1. Download the archive.
2. Right-click the ZIP file.
3. Select **Extract All**.
4. Choose a destination folder.
5. Open the extracted folder.

Do not run the application directly from the ZIP archive.

## 3. First launch: Microsoft Defender SmartScreen

When launching StackingForge for the first time, Windows may display a warning titled:

**"Windows protected your PC"**

This message may appear because StackingForge is independently distributed software and does not currently have a digital signature recognized by Windows or sufficient application reputation.

If you downloaded the application from the official repository, follow these steps.

### Procedure

1. Run the StackingForge executable.
2. When the SmartScreen warning appears, click **More info**.
3. Check the application name and publisher information.
4. If you have verified the file's origin, click **Run anyway**.

Windows will then allow the application to launch.

**Note:** If the "Run anyway" option is unavailable, do not attempt to bypass a security policy that may have been imposed by your organization. Also check that the warning is actually from SmartScreen and not Smart App Control.

## 4. Microsoft Defender Smart App Control (SAC)

Smart App Control is an additional security feature available on certain Windows 11 installations.

Unlike SmartScreen, this feature can completely prevent an application from running if it is considered untrusted.

In this situation, Windows may block StackingForge without providing an option to continue running it.

### How to check whether Smart App Control is enabled

1. Open **Windows Settings**.
2. Go to **Privacy & security**.
3. Open **Windows Security**.
4. Select **App & browser control**.
5. Check the **Smart App Control settings**.

You may encounter three different states:

- **Evaluation:** Windows evaluates applications without enforcing Smart App Control blocking.
- **On:** Smart App Control checks applications and may block those it considers untrusted.
- **Off:** Smart App Control is no longer enforcing this protection.

### How to run StackingForge if Smart App Control blocks it

Smart App Control does not provide an exception list to individually allow specific applications.

If this protection blocks StackingForge, there is no way to override the restriction for this application alone.

StackingForge is a free, independently developed and distributed project, without a paid digital code-signing certificate. As a result, this type of restriction may occur on some Windows 11 computers.

**The only way to run the application in this situation is to turn off Smart App Control.**

To do so:

1. Open **Windows Settings**.
2. Go to **Privacy & security**.
3. Open **Windows Security**.
4. Select **App & browser control**.
5. Click **Smart App Control settings**.
6. Select **Off**.
7. Confirm your choice if Windows asks you to do so.
8. Restart your computer if necessary, then try launching StackingForge again.

**Important:**
- Turning off Smart App Control reduces Windows protection against untrusted applications.
- Depending on your Windows version, re-enabling this feature may require resetting or reinstalling Windows.
- We do not recommend disabling this protection solely to use StackingForge. This is your decision and should be made with full awareness of the security implications.

If you prefer to keep Smart App Control enabled, unfortunately, you will not be able to use StackingForge as long as this protection blocks its execution.

## 5. Antivirus and other security software

Other antivirus or security applications may also flag or block recently released software.

If you receive a security alert:

- Make sure you downloaded StackingForge from the official repository.
- Verify that the file matches the intended release.
- Check the alert details in your security software.
- Do not disable your antivirus to bypass a warning.
- Do not restore quarantined files without verifying their origin and trustworthiness.

## 6. Launching StackingForge

Once any security warnings have been addressed:

1. Open the folder containing StackingForge.
2. Run the application's executable file.
3. Wait for the interface to load.

No additional installation is required if the downloaded version is distributed as a standalone application.

## 7. Reporting an issue

If StackingForge still does not start or you encounter an installation problem, you can report it in the repository's **Issues** section.

[**Report an issue – GitHub Issues**](https://github.com/Jefyll/StackingForge-Public/issues)

## 8. About StackingForge

StackingForge is a project originally developed for personal use and subsequently shared freely with the community.

It is provided free of charge, without any guarantee of availability, universal compatibility or support.

Improvements, bug fixes and new features are developed in the developer's spare time, depending on available time and resources.

Thank you for your interest and for helping improve StackingForge!

