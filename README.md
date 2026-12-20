# Kernel-

Personal Android and Linux development workspace.

## Repository contents

This repository contains GitHub Actions workflows for the projects and devices listed below:

- `.github/workflows/android-vlc.yml` — VLC/Kinetix Media build workflow.
- `.github/workflows/build-a205f-kernel.yml` — Samsung Galaxy A20 (SM-A205F) kernel build workflow.
- `.github/workflows/build_kernel_v8.yml` — Xiaomi Mi A2 (jasmine_sprout) kernel build workflow.

## Usage

1. Open the **Actions** tab.
2. Select the workflow for the intended project or device.
3. Review the workflow inputs and defaults before starting a run.
4. Start the workflow and monitor its logs.
5. Download generated artifacts from the completed workflow run, when available.

## Important notes

- Check each workflow's inputs and source configuration before building.
- Device compatibility depends on the selected source tree, toolchain, configuration, and build options.
- A successful build does not by itself guarantee that an image is safe to flash.
- Keep backups of important data and retain a known-working boot image before testing custom builds.
- Do not share build logs containing personal information, credentials, or access tokens.

## Maintenance

Changes to workflows should be tested with YAML validation and reviewed before merging. Avoid changing toolchains, kernel configuration, packaging, or device-specific settings without verifying their compatibility with the target project.

## Disclaimer

This repository is provided for development and experimentation. Use generated files at your own risk.