The QEMU † emulator allows you view and verify your customizations. It will launch automatically and boot the generated ISO for testing purposes.

While customizing newer versions of Ubuntu (Ubuntu Server Groovy Gorilla 21.10 and newer, Ubuntu Desktop 23.04 Lunar Lobster and newer), some of your customizations may not be visible in the Live Environment because the "overlay" file system (that contains the Subiquity Installer snap package) may obscure your changes. However, when you install your modified OS, the "overlay" file system is not copied onto your computer, and the customizations you made on the [Terminal page](https://github.com/PJ-Singh-001/Cubic/wiki/Terminal-Page) will be installed.

<img src="https://github.com/PJ-Singh-001/Cubic/blob/release/screenshots/Cubic%20Project%20Test%20Page.png" width="600"/>

The Cubic Test page displays information about the ISO running in the emulator, including the custom disk file name, directory path, version, volume id, release, and disk name. If you clicked the <kbd>Test</kbd> button on the [Project page](https://github.com/PJ-Singh-001/Cubic/wiki/Project-Page), this information will reflect the previously generated disk image and may not match your changes on the [Project page](https://github.com/PJ-Singh-001/Cubic/wiki/Project-Page). If you clicked the <kbd>Test</kbd> button on the [Finish page](https://github.com/PJ-Singh-001/Cubic/wiki/Finish-Page), this information will reflect the newly generated disk image and will match your changes on the [Project page](https://github.com/PJ-Singh-001/Cubic/wiki/Project-Page).

Clicking the folder icon next to the custom disk file name opens a file browser displaying this file. Clicking the folder icon next to the checksum file name opens a file browser displaying this file.

If the emulator launched successfully, a <kbd>Stop</kbd> button will appear in the header bar. Clicking the <kbd>Stop</kbd> button will terminate the emulator and automatically navigate to the previous page.

If the emulator could not be launched, the message, "Error. Unable to test the generated disk image," will be displayed, and a <kbd>Back</kbd> button will appear in the header bar. Clicking the <kbd>Back</kbd> button will navigate to the previous page.

Cubic automatically selects necessary parameters and options to start the emulator. System memory is allocated automatically based on available memory, while reserving at least 512 GB for the system. The emulator has access to all CPU cores and audio is delivered through a simulated Intel 82801AA AC97 Audio compatible sound card and a simulated Intel HD Audio Controller and HDA codec.

<img src="https://github.com/PJ-Singh-001/Cubic/blob/release/screenshots/Cubic%20Finish%20Test%20Page.png" width="600"/>

<kbd>Ctrl</kbd>-<kbd>Alt</kbd>-<kbd>G</kbd> or <kbd>Ctrl</kbd>-<kbd>Alt</kbd> can be used to toggle mouse capture, if necessary (such as when customizing a server ISO). The actual key combination will be shown at the top of the emulator window, whenever the mouse and keyboard input are captured by the emulator.

When the emulator exits, Cubic will automatically navigate to the previous page. If you had clicked the <kbd>Test</kbd> button on the [Project page](https://github.com/PJ-Singh-001/Cubic/wiki/Project-Page), Cubic will automatically navigate to the [Project page](https://github.com/PJ-Singh-001/Cubic/wiki/Project-Page). If you had clicked the <kbd>Test</kbd> button on the [Finish page](https://github.com/PJ-Singh-001/Cubic/wiki/Finish-Page), Cubic will automatically navigate to the [Finish page](https://github.com/PJ-Singh-001/Cubic/wiki/Finish-Page).

The emulator may be exited by shutting down the OS being tested or by clicking the <kbd>Stop</kbd> button on this page. Note that exiting Cubic also exits the emulator.

Notes:

- Your customized ISO can not be installed in the the QEMU emulator because this environment does not have any disk storage.
- It is not recommended to run Cubic inside a virtual machine, because the QEMU emulator will not have access to the host system's CPU virtualization capabilities, and performance will be severely degraded. Instead, install and run Cubic directly on your host machine.

† QEMU is an open source machine emulator and virtualizer. See https://www.qemu.org for further information. You may report QEMU bugs at https://gitlab.com/qemu-project/qemu/-/issues.