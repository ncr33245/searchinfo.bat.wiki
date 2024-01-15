---

# Information Choice Batch Script Wiki

## Introduction

The Information Choice Batch Script is a versatile tool that allows users to access various system-related information through a menu-driven interface. This wiki provides comprehensive documentation to help users understand and utilize the script effectively.

## Usage

### Running the Script

1. Download the batch file (`InformationChoice.bat`).
2. Double-click on the batch file to execute it.
3. Follow the on-screen menu to select different information options.

## Menu Options

The script presents users with the following menu options:

1. **System Information:**
   - Displays details about the operating system, processor, memory, disk drives, network interfaces, and installed programs.

2. **Disk Space:**
   - Provides information about disk space usage, including the size and free space on logical disks.

3. **Network Information:**
   - Shows comprehensive network information using the `ipconfig` command.

4. **Exit:**
   - Exits the script.

## Information Sections

### System Information (`:SystemInformation`)

- Displays various system-related details using commands such as `systeminfo`, `wmic cpu`, `wmic memorychip`, `wmic diskdrive`, `ipconfig`, and `wmic product`.

### Disk Space (`:DiskSpace`)

- Provides information about disk space using the `wmic logicaldisk` command, showing details such as caption, size, and free space.

### Network Information (`:NetworkInformation`)

- Displays network-related information using the `ipconfig /all` command.

## Security Policy

Refer to the [Security Policy](link-to-security-policy.md) for information on user input validation, handling of sensitive information, and security measures implemented in the script.

## User Responsibilities

Users are encouraged to follow best practices and guidelines outlined in the [User Responsibilities](link-to-user-responsibilities.md) section to ensure a secure and efficient usage experience.

## Disclaimer

Review the [Disclaimer](link-to-disclaimer.md) section for important information regarding the script's usage and limitations.

## Conclusion

The Information Choice Batch Script provides a user-friendly interface to access essential system information. Feel free to explore and customize the script based on your specific needs. If you have any questions or encounter issues, refer to the [Issues](link-to-issues.md) section for guidance.

---
