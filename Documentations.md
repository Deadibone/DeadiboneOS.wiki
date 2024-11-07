# Documentations

Welcome to the DeadiboneOS documentations! This section provides comprehensive guides and resources for users and developers.

## User Guide

### Navigating the OS
- **Command Line**: Basic command line usage for executing scripts and managing files.

### Basic Commands
- `ls`: List files and directories.
- `cd [directory]`: Change the current directory.
- `exit`: Exit DeadiboneOS.

### Customizing Settings
- Configuration files can be modified to change the default behavior of applications.
- **config.txt**: Located in application directories, this file allows you to set default scripts and other preferences.

## Application Management

### Installing Applications
- There are 2 ways. This is the first way:
1. Navigate to the `apps` directory.
2. Place your application folder here, including any Python scripts and a `config.txt` file if necessary.
- The second way:
1. Use the install command to install GitHub repos: install <github-username/repo-name> 
For example: 
``` command
install Deadibone/Browserly
```
 to install the Browserly browser.

### Running Applications
- Run any installed application by typing its name in the command line.
- If a `config.txt` specifies a default script, it will run automatically.

### Managing Installed Applications
- To remove an application, simply delete its folder from the `apps` directory.
- Ensure that no scripts are running before deletion.

## Developer Guide

### Overview of the Codebase
- The codebase is organized into several key components:
  - **Main Application**: The core functionality of DeadiboneOS.
  - **App Management**: Handles installation and execution of applications.
  - **Utilities**: Common functions used throughout the OS.

### How to Contribute
- Contributions are welcome! Here’s how to get started:
  1. Fork the repository.
  2. Make your changes and test them thoroughly.
  3. Submit a pull request with a clear description of your changes.

### Guidelines for Creating Applications
- Follow the structure of existing applications for compatibility.
- Include a `config.txt` file to set default behaviors.
In the `config.txt` , include:
``` config
Default-script:<default-script.py>
```
- Document your application in a README file within its directory.

---

For further assistance, please refer to the [FAQs](faqs) or open an [issue](https://github.com/Deadibone/DeadiboneOS/issues). 
