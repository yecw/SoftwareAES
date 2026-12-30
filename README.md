# SoftwareAES

Software AES-CBC through IOAESAccelerator. `NativeAES` subclasses the original `IOAESAccelerator` and runs CBC through the kernel AES helpers.

This tree is the iOS 16.7.16 (`20H392`) 16 KiB snapshot used by the OnePlus 8T port. The sources are the in-tree `NativeAES.cpp`, `OriginalAESABI.h`, and `OriginalAESBindings.cpp` produced by the kebab XNU 8796 patch series in [`yecw/kebab-ios16-gpu`](https://github.com/yecw/kebab-ios16-gpu) at `ac19788000534d6ae8686fbc83a27172eaa452cb` (`orig-display-migration`). The same AES patches are present in [`yecw/UniXNU-kebab`](https://github.com/yecw/UniXNU-kebab) at `2974385b19ce72cf111a705e0105e86ac57e23ed`.

The snapshot starts from official [UniXNU/SoftwareAES](https://github.com/UniXNU/SoftwareAES) at catalog pin `4a45326da5c2cd6fe6813d79ee43db20805628af` and then carries the 20H392 adaptations: KAT diagnostics, `kebab_software_aes=1` opt-in, static UPL bounds, hardware-root nonce selector 2212, and FairPlay selector 2201. Official `main` is a later tree (Darwin 26 ABI, ECB/CTR, host tests) and was not mixed in.

Landed sources keep the official filenames `NativeAES.cpp` and `OriginalAESABI.h`. `OriginalAESBindings.cpp` holds the pinned 20H392 `IOAESAccelerator` aliases used by the current in-tree 16K link. The `IOWatchdog` aliases that share that XNU file stay with the watchdog backend. `NativeAES.cpp` still includes the device header `kebab_data_setup_policy.h` and compiles only under `KEBAB`.

The catalog build entry points remain `build-arm-driver.py SoftwareAES` and `build-software-aes-bindings.py`. The current 16K device trees still compile this driver from the XNU patch series.

Build and interface details: [documentation](https://unixnu.com/drivers/software-aes). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
