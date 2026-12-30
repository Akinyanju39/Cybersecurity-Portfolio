# File Permissions in Linux

## Project Overview

This project demonstrates my ability to manage file and directory permissions using the Linux command-line interface. The objective was to review existing permissions, identify inappropriate access levels, and modify permissions to protect sensitive information.

This project was completed as part of the Google Cybersecurity Professional Certificate in a simulated training environment.

## Project Objectives

- Inspect file and directory permissions.
- Identify unauthorized access permissions.
- Modify permissions using Linux commands.
- Protect sensitive and hidden files.
- Apply the principle of least privilege.
- Verify changes to file and directory permissions.

## Tools and Technologies

- Linux Operating System
- Bash Command-Line Interface
- Linux File System
- Access Control and Permissions

## 1. Check File and Directory Details

To inspect existing file permissions, ownership, and modification dates, I used the following command:

```bash
ls -l
```

To display hidden files and their permissions, I used:

```bash
ls -la
```

These commands allow me to review existing access permissions and identify potential security concerns.

## 2. Understand Linux File Permissions

Linux file permissions are represented by a string of ten characters.

Example:

```text
-rw-r--r--
```

| Component | Meaning |
| --- | --- |
| - | Regular file |
| rw- | Owner: read and write |
| r-- | Group: read only |
| r-- | Others: read only |

Linux permissions are divided into three categories: owner, group, and others.

The three primary permission types are:

- r = Read
- w = Write
- x = Execute

Understanding these permissions is essential for preventing unauthorized access and modifications.

## 3. Modify File Permissions

To remove write permissions for other users on a file named public_notes.txt, I used:

```bash
chmod o-w public_notes.txt
```

Command breakdown:

- chmod: Changes file permissions.
- o: Refers to other users.
- -w: Removes write permission.

To inspect the updated permissions, I used:

```bash
ls -l
```

This change prevents users in the others category from modifying the file.

## 4. Secure Hidden Files

Hidden files in Linux begin with a period.

To remove read and write permissions from group members and other users on a hidden configuration file, I used:

```bash
chmod go-rw .config_file
```

Command breakdown:

- g: Group permissions.
- o: Other user permissions.
- -rw: Removes read and write permissions.

To inspect the updated permissions, I used:

```bash
ls -la
```

This restricts group members and other users from reading or modifying the configuration file.

## 5. Modify Directory Permissions

To remove group write permissions from the secure_docs directory, I used:

```bash
chmod g-w secure_docs
```

To inspect the directory permissions, I used:

```bash
ls -ld secure_docs
```

Removing group write permissions helps prevent unauthorized changes to directory entries.

## Security Principles Applied

- Principle of Least Privilege
- Access Control
- Data Confidentiality
- Data Integrity
- File System Security
- Permission Verification

## Technical Skills Demonstrated

| Skill | Application |
| --- | --- |
| Linux CLI | Executing system commands |
| File System Management | Inspecting files and directories |
| Access Control | Managing user permissions |
| Security Hardening | Restricting unnecessary access |
| Technical Troubleshooting | Inspecting and verifying changes |
| Technical Documentation | Documenting commands and their purpose |

## Key Takeaways

Through this project, I developed a stronger understanding of how Linux file permissions contribute to system security.

I learned how to identify inappropriate permissions, restrict unnecessary access, and inspect permission changes using command-line tools.

These skills are applicable to IT support, system administration, cybersecurity operations, and information security.

## Project Summary

This project demonstrates foundational Linux administration and cybersecurity skills through practical access control exercises. Proper permission management helps organizations protect sensitive information and reduce the risk of unauthorized access.

---

Author: Derrick Akinyanju

Program: Google Cybersecurity Professional Certificate

Project Type: Hands-on Cybersecurity Training
