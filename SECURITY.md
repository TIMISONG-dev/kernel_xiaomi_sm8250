# Security policy

## Report a vulnerability

Contact an Alioth maintainer through an established private channel. If you
need a private channel, ask a maintainer to arrange one before sharing details.
Keep vulnerability details out of public issues and pull requests.

Include the affected device and ROM build, build variant and recovery variant,
source commit IDs, expected and observed behavior, and relevant sanitized
logs or policy evidence. Keep personal data and credentials out of reports.

## Alioth source and SELinux review

The public Evolution X Android 17 Alioth build uses stock recovery. For an
optional enhanced recovery build, review its separately applied changes and
identify the recovery image in any findings.

| ROM checkout path | Source and review scope |
| --- | --- |
| `kernel/xiaomi/sm8250` | This repository provides the kernel source and device configuration. |
| `device/xiaomi/alioth` | [Alioth device tree](https://github.com/PocoF3Releases/device_xiaomi_alioth/blob/aosp-17/SECURITY.md) selects the device configuration and vendor policy. |
| `device/xiaomi/sm8250-common` | [SM8250 common tree](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common/blob/aosp-17/SECURITY.md) supplies shared BoardConfig and system_ext and vendor policy. |
| `hardware/xiaomi` | [Xiaomi hardware tree](https://github.com/PocoF3Releases/hardware_xiaomi/blob/cnb/SECURITY.md) supplies SELinux policy, AIDL and HIDL interfaces, and HAL implementations selected by the product. |
| `system/sepolicy` | [Evolution X platform policy](https://github.com/Evolution-X/system_sepolicy/tree/cnb), selected by the ROM manifest. |
| `device/qcom/sepolicy_vndr` | Qualcomm vendor policy umbrella. The top-level `SEPolicy.mk` uses `hardware/qcom-caf/common/qcom_defs.mk` to select [`legacy-um/SEPolicy.mk`](https://github.com/LineageOS/android_device_qcom_sepolicy_vndr/blob/lineage-24.0-legacy-um/SEPolicy.mk) for Kona. |
| `device/lineage/sepolicy` | [Evolution X device policy](https://github.com/Evolution-X/device_evolution_sepolicy/tree/cnb), selected by the ROM manifest. |

Use the [Evolution X manifest](https://github.com/Evolution-X/manifest/tree/cnb) and the resolved source
revisions for the exact shipped build. Follow the product and BoardConfig
includes to identify active inputs, then check the compiled SELinux policy and
partition policy artifacts from that build. Record source findings separately
from build and device verification.

A kernel-only Daybreak scan cannot establish which rules ship or how they
behave on a device. Configure each required repository explicitly in the
analysis environment and verify its checkout revision. These links identify
canonical sources. Review policy in its owning repository.
