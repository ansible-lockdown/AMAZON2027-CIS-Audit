# Changes to AMAZON2027-CIS-Audit

## Beta 0.0.1 - Amazon Linux 2027, based on CIS Amazon Linux 2023 Benchmark v2.0.0
## November 2026 - QA fixes

- CISv8 metadata removed
- 1.1.2.5.1: duplicate NIST800-53R4 key removed
- 1.3.1.x: skipped with a reason when SELinux is disabled
- 1.4.2: mode 0 accepted
- 1.5.x: persisted sysctl values read last-wins
- 1.7.x: banner lines matched literally
- 2.1.x, 3.1.2: not installed or masked accepted
- 2.1.16: nginx-plus checked
- 3.1.1: rewritten for POSIX sh, IPv6-less kernel accepted
- 3.3.2.x: IPv6 tests follow the kernel
- 5.1.8: allow and deny values matched literally
- 5.2.5, 6.2.3.3: sudo log path from the role
- 5.3.3.2.1, 5.3.3.2.2: value ranges fixed
- 5.4.1.3: lower PASS_WARN_AGE rejected
- 6.1.3.1: service account log owner and group checked
- 6.2.1.2, 6.2.1.3: at least one boot entry required
- 6.2.2.2-6.2.2.4: patterns anchored
- 6.2.3.x: syscall checks follow ausyscall, any order
- 6.2.3.2: -C and auid filter required per arch
- 6.3.3: audit tool paths matched as regexes, /usr/bin accepted, no autrace
- 7.2.9: skipped unless the role manages dot files
- vars: sudo log location, dotperm and system_is_ec2, sshd_config_file 00-cis.conf
- syver.yml: IPv6 kernel discovery
- README typos and variable names fixed
- 2.1.x, 3.1.2: not enabled and inactive accepted for installed packages
- 5.1.8, 5.1.19: sshd_config read once
- 5.3.3.2.1, 5.3.3.2.2: weaker values in any file fail
- 6.3.2, 6.3.3: skipped with a reason on EC2
