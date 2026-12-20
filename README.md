# Kernel Lab

Personal Android and Linux development workspace by **Mahefooz (TechAdDict)**.

I explore operating-system internals, device support, kernel builds, and automation through hands-on experimentation and open-source projects.

## Focus areas

- Android kernel development and debugging
- Custom ROM device trees and vendor integration
- Linux build systems and toolchains
- Build automation with GitHub Actions
- Hardware and software diagnostics

## Device and project workflows

This repository currently contains GitHub Actions workflows for:

| Workflow | Target |
|---|---|
| `.github/workflows/android-vlc.yml` | VLC / Kinetix Media build |
| `.github/workflows/build-a205f-kernel.yml` | Samsung Galaxy A20 (SM-A205F) kernel build |
| `.github/workflows/build_kernel_v8.yml` | Xiaomi Mi A2 (jasmine_sprout) kernel build |

Check each workflow's inputs and source configuration before starting a build. Workflow availability does not imply that every configuration is currently tested or supported.

## Related repositories

- [Xiaomi Mi A2 kernel source](https://github.com/mahefooz1710/kernel_xiaomi_jasmine_sprout)
- [SDM660 kernel source](https://github.com/mahefooz1710/android_kernel_xiaomi_sdm660)
- [Xiaomi Mi A2 device tree](https://github.com/mahefooz1710/android_device_xiaomi_jasmine_sprout)

## Using the workflows

1. Open the **Actions** tab.
2. Select the workflow for the intended project or device.
3. Review all inputs, source references, and build options.
4. Start the workflow and monitor its logs.
5. Download artifacts only after checking the run result and build output.

## Safety and compatibility

- A successful build does not guarantee that an image is safe to flash.
- Verify device model, partition layout, firmware requirements, and recovery method before testing.
- Keep a backup and a known-working boot image.
- Do not publish logs containing credentials, access tokens, or personal data.
- Treat experimental builds as unverified until tested on the exact target device.

## Development principles

- Prefer reproducible builds and documented changes.
- Preserve upstream attribution and applicable licenses.
- Validate workflow changes before relying on generated artifacts.
- Clearly distinguish tested results from experiments.

## Disclaimer

Projects and workflows are provided for learning, research, and development. Use generated files at your own risk.

---

**TechAdDict | Mahefooz1710**
