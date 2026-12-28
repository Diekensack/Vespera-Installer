# Lyrics Generator – Windows Installer

This installer installs **Lyrics Generator** on Windows. End users do not need a
Python installation.

## Download

Download the latest version from the [Releases](../../releases/latest) page:

`LyricsGenerator-Setup.exe`

## Installation

1. Download `LyricsGenerator-Setup.exe`.
2. Start the installer.
3. Follow the installation steps.
4. Optionally create a desktop shortcut.
5. Start Lyrics Generator from the Start Menu or desktop shortcut.

The application is installed under:

```text
C:\Program Files\LyricsGenerator
```

## Requirements

- Windows
- Microsoft PowerPoint for the preferred PowerPoint-to-PDF export
- LibreOffice as a fallback for PDF export
- Microsoft Edge for live output on a second screen

The application can start without PowerPoint or LibreOffice, but some export and
presentation features may not be available.

## Smart App Control (SAC)

Windows 11 Smart App Control may prevent the installer from running because this
application is not currently signed with a trusted code-signing certificate.

If SAC blocks the installer, open:

**Windows Security → App & browser control → Smart App Control settings**

and set Smart App Control to **Off** before running the installer again.

Important: After installing all available Windows updates, Smart App Control may be
available for reactivation without reinstalling Windows. This depends on the device
and the current Windows version. Check the Smart App Control settings after the
updates have been installed. Only disable SAC if you understand and accept this
security trade-off.

## User data and settings

Personal data is stored outside the protected installation directory, per Windows
user, under:

```text
%LOCALAPPDATA%\LyricsGenerator
```

This directory can contain:

- Settings
- DeepL API key
- Personal PowerPoint templates
- Generated presentations
- Imported files
- The presentation library

Uninstalling the application does not automatically remove these personal files.

## Privacy and credentials

Any DeepL API key is stored locally on the user's computer and is not published in
this repository.

## Support

For questions, bug reports or suggestions, use the contact option shown in the
application or open an issue in the source repository.

## License and responsibility

Lyrics Generator is provided privately and free of charge. There is no entitlement to
availability, support, updates or bug fixes.

The respective user is solely responsible for content processed or created with the
application, especially song lyrics, translations and CCLI/copyright information.
