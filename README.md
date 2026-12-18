### AMD EPYC Linux Validation Exerciser Suite
AMD EPYC Linux Validation Exerciser Suite (ELVES) is a Linux Kernel test suite for AMD EPYC servers
created and maintained by the AMD Linux test validation team.

The purpose is to host AMD EPYC feature-specific test cases that can run on the upstream Linux kernel. This
test repository will include AMD EPYC feature-specific tests, such as IOMMU, RAS, PQOS, Bus Lock Trap, and
virtualization-related test cases, as well as details on how each feature can be validated on AMD EPYC servers.

This repository contains a wrapper script and configuration files to allow the user to set up
Avocado Test Framework and run a suite of tests to help verify AMD EPYC Feature on baremetal and 
in a virtual machine environment.

### Supported Linux Distributions Version
Host Operating system - Ubuntu 26.04.1 LTS (Resolute Raccoon)<br>
Guest Operating system - Ubuntu 26.04.1 LTS (Resolute Raccoon)

Additional downstream host operating systems, validated component levels, and run instructions are maintained on the [`downstream` branch](https://github.com/AMDESE/elves/tree/downstream); see [`downstream/README.md`](https://github.com/AMDESE/elves/blob/downstream/downstream/README.md) there.

### Supported component versions
The test cases published in this repository are validated with the following component versions:
- **Baremetal OS kernel**:
    * Minimum upstream kernel version: v6.14
    * Latest tested upstream stable version: v7.3.6
- **KVM guest kernel**:
    * upstream stable version: v7.3.6
- **QEMU**: v11.1.4
- **OVMF (EDK2)**: edk2-stable202611

### Supported Hardware
AMD EPYC 3rd Generation Processors Family 19h (codenamed "Milan")<br>
AMD EPYC 4th Generation Processors Family 19h (codenamed "Genoa")<br>
AMD EPYC 5th Generation processors Family 1Ah (codenamed "Turin")<br>
AMD EPYC 6th Generation processors Family 1Ah (codenamed "Venice")

### Steps to run the testcases
##### Note: Tests should be run with the superuser permissions.

1. Ensure that python3 and python3-pip packages are installed on the host operating system.
    ```bash
    apt install python3 python3-pip
    ```

2. If virtualization testcases need to be run, the guest disk image should be created by running create_guest_image.sh provided in this repository
    ```bash
    git clone https://github.com/AMDESE/elves.git
    cd elves
    bash create_guest_image.sh
    ```
    Note:
    1. The default disk image is Ubuntu 26.04.1 LTS (Resolute Raccoon). `--image-path` or `--image-url` can also customize another Ubuntu/Debian or RHEL-family cloud image.
    2. When creating a guest image on a physical host with the SIT kernel module enabled, the appliance's IPv4 interface may fail to configure properly due to interference from the SIT0 interface. This issue is fixed in upstream libguestfs [commit](https://github.com/libguestfs/libguestfs/commit/dc218b25f0bc2704918748e4e8120ec436783e58).

3. Bootstrap the avocado environment:
    ```bash
    python3 ./avocado-setup.py --bootstrap --enable-kvm --install-deps --no-download
    ```
    Note: Remove --enable-kvm flag from above command if you are planning to run only baremetal testcases<br>

4. The AMD EPYC Feature specific test cases published for baremetal/host and virtualization:
    ```
    Baremetal testcases published under configuration file : elves/config/tests/host/AMD_elves.cfg
    Virtualization testcases published under configuration file : elves/config/tests/guest/qemu/AMD_elves.cfg
    ```

    Below are the locations of current Baremetal AMD EPYC Feature specific test cases hosted in [avocado-misc-tests](https://github.com/AMDESE/avocado-misc-tests/tree/AMD_elves):
    ```
    ras/amd/mce_mca
    ras/amd/smca_bank_types.py
    ras/amd/smca_thr_interrupt.py
    ras/amd/apei_thr_limit.py
    qos/pqos/
        qos.py
        qos-llc-test.py
        qos-mbm-test.py
        sysfs-qos-llc-test.py
        sysfs-qos-mbm-test.py
        sysfs-qos-rmid-pin-test.py
    buslock/
    io/iommu/
        iommu_tests.py (now also covers PASID, ATS and PRI feature detection, and domain change on SNP hosts that support SNP Page Mode 0)
        amd/iommu_v2pgmode_test.py
        interrupt.py
        sva.py
    memory/
        page_table.py
    kvm/
        kvm_unittest.py
    cxl/cxl_test.py.data/
        driver-basic.py
        cxl-numa.py
        daxctl.py
        uefi.py
        online-offline.py
    cpu/
        rapl-core-energy.py
        rapl-pkg-energy.py
        hwmon-powercap.py
        pmqos-cpu-latency.py
        cpuidle-usage.py
        em_cpuidle.py
        amd_cpu_topology.py
        fred.py
        avx512.py (Add BF16, VP2INTERSECT and FP16 checks)
    kernel/
        srso_mitigation.py
        tlbi_test.py
        amd_tlb_size.py
        kselftest.py used to run below AMD EPYC Feature specific test
            kvm: kvm_buslock_test
            cpufreq: basic, sptest1, sptest2
            cppc: amd-pstate basic (validates the CPPC Performance Priority feature)
            iommufd: iommufd selftests
            vfio: vfio selftests (including vfio-pci SR-IOV)
    ```
    There exists a readme file in each of above the test directories explaining the feature and the input requirements.

    Below are the current AMD EPYC virtualization Feature specific test cases hosted in [tp-qemu](https://github.com/AMDESE/tp-qemu/tree/AMD_elves)
    ```
    AMD CVM guest boot tests: qemu/tests/amd_cvm_boot.py
    AMD SNP guest attestation (VMPL- and measurement-aware, with launch-measurement verification): qemu/tests/snp_basic_config.py along with qemu/tests/cfg/snp_attestation.cfg
    Idle HLT Intercept: qemu/tests/idlehlt.py
    EPYC-cpu model verification: qemu/tests/x86_cpu_model.py
    SNP host kernel parameter verification: qemu/tests/test_snp_params.py
    Kdump/kexec verification on AMD CVM: generic/tests/kdump.py
    Segmented RMP table validation: qemu/tests/segmented_rmp_validation.py
    Guest boot tests with VFIO PCI passthrough and guest IOMMU modes (including emulated AMD IOMMU, along with IOMMU DMA remap and interrupt remap, with high vCPU variants wired in `qemu/tests/cfg/`, and SEV-SNP guests with a passthrough device through `qemu/tests/cfg/qemu_snp_boot.cfg`): qemu/tests/qemu_pci_passthrough.py
    Local live migration with Mellanox VF and IOMMU or device dirty tracking: qemu/tests/local_migration_with_mlnx.py
    SEV-SNP Secure TSC and debug-swap verification: qemu/tests/snp_sev_features.py along with qemu/tests/cfg/snp_sev_features.cfg
    AMD Page Modification Logging (PML) verification during local live migration: qemu/tests/kvm_amd_pml_migration.py along with qemu/tests/cfg/kvm_amd_pml_migration.cfg
    srso mitigation verification test using avocado-misc-test: generic/tests/avocado_guest.py
    ```

5. To run the testcases users should be updating the testcase specific inputs, guidance for which is provided in the respective test README files and test configuration files.
    Running the testcases:
    ```bash
    Running both baremetal and virtualization testcases:
    python3 ./avocado-setup.py --nrunner --vt qemu --run-suite host_AMD_elves,guest_AMD_elves --guest-os 26.04-server.x86_64 --no-download
    Running only baremetal testcases:
    python3 ./avocado-setup.py --nrunner --run-suite host_AMD_elves --no-download
    Running only virtualization testcases:
    python3 ./avocado-setup.py --nrunner --vt qemu --run-suite guest_AMD_elves --guest-os 26.04-server.x86_64 --no-download
    ```

The ELVES project is forked from [tests](https://github.com/lop-devops/tests). We intend to funnel relevant changes back to the parent project. If you encounter any issues related to the AMD platform-specific IP testcases listed above, we kindly ask that you open a GitHub issue in this repository. Please provide detailed information following the bug report template to help us address the problem efficiently.

For any issues related to the parent project or other projects mentioned in the references section, we encourage you to open an issue in the respective parent repository. Since all referenced projects are open-source, you are also welcome to contribute directly to them.

### Reference Kernel Configurations
The `reference_kconfig` folder contains sample host and guest kernel configuration files used to validate the test cases in this repository. 

### References:
[Avocado Test Framework](https://github.com/avocado-framework/avocado)<br>
[Avocado Test Framework documenation](https://avocado-framework.readthedocs.io/en/103.0/)<br>
[Avocado Tests repository](https://github.com/lop-devops/test)<br>
[Avocado-vt Plugin for KVM](https://github.com/avocado-framework/avocado-vt)<br>
KVM Tests: [Qemu Test repository](https://github.com/autotest/tp-qemu), [Libvirt Test repository](https://github.com/autotest/tp-libvirt)

### Known Issues and Limitation:

1. Recent Linux kernel versions (starting from v6.17.8) have been disabling RDSEED on AMD EPYC platforms based on Zen 5 architecture, citing AMD security bulletin AMD-SB-7055[](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7055.html). As a result, the CPU model verification test cases are cancelled on whenever RDSEED is listed as an unavailable feature. This is a known limitation that is currently under investigation to determine whether the fix should be applied in the test case or in QEMU.

2. Recent firmware versions on AMD EPYC platforms include security patches that prevent SEV-ES guest types from booting when SNP support is enabled. A workaround for booting SEV-ES guests is to either disable SEV-SNP in the BIOS or boot the kernel with the `sev=nosnp` command-line parameter.

3. Kdump/kexec test inside a SEV-SNP guest (`kdump.one_vm.basic.sev_snp`) is expected to fail on upstream kernels from v7.0 that do not include [x86/sev: Handle DR7 accesses in the #VC handler after GHCB teardown](https://git.kernel.org/linus/a7505e93b280) (`a7505e93b280`). The fix is in mainline from v7.4-rc6 onwards and in the v7.3.9 onwards stable release.

4. The SEV-SNP Secure TSC and debug-swap test (`snp_sev_features`) needs a QEMU build that supports the `secure-tsc`, `tsc-frequency` and `debug-swap` properties of `sev-snp-guest`. It was tested with QEMU v11.2.0-rc0. QEMU v11.1.4, the version supported for released features, cancels the test because `sev-snp-guest` is missing `secure-tsc`, `tsc-frequency` and `debug-swap`.

5. The PML live migration test (`kvm_amd_pml_migration`) needs a host kernel whose KVM supports AMD Page Modification Logging (PML). It was validated on a 7.4.0-rc1 based kernel. On kernel v7.3.6, where KVM has no PML module parameter, the test is cancelled. It is also cancelled on processors without AMD PML support (AMD EPYC 3rd, 4th and 5th Generation).

Also refer to [Issues](https://github.com/AMDESE/elves/issues) in this repository for details on bugs, limitations, future enhancements, and investigations.

Click [here](https://github.com/AMDESE/elves/issues/new/choose) to open a new issue.
