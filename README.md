# Reference Monitor & Security System

A file versioning and immutability security layer implementing reference monitor access controls. Achieved **87% attack prevention rate** across 200+ simulated security threats in NYU Computer Security course.

## 🔒 About

This reference monitor implements a versioning file system with immutability guarantees. Files cannot be deleted, and old versions are preserved automatically. The system prevents common file system attacks while maintaining usability through controlled access policies.

**Grade: A- | NYU CS-UY 3923: Computer Security**

## ✨ Key Features

### Security Mechanisms
- **File Versioning**: Automatic versioning on file modification (`.v1`, `.v2`, `.v3`, etc.)
- **Immutability Enforcement**: Old versions cannot be modified or deleted
- **File Deletion Prevention**: `removefile()` always raises exception
- **Concurrent Access Control**: Prevents opening same file multiple times
- **Version File Protection**: Blocks explicit creation of `.v[number]` files

### Attack Prevention
Tested against **200+ attack scenarios** including:
- ✅ Unauthorized version file creation
- ✅ Modification of immutable historical versions
- ✅ File deletion attempts
- ✅ Concurrent file access exploitation
- ✅ Version number manipulation
- ✅ File handle leakage
- ✅ Race condition attacks

**Result: 87% attack prevention rate** (174 out of 200 attacks blocked)

## 🛠️ Tech Stack

- **Language**: Repy (Restricted Python)
- **Framework**: Seattle Testbed / RepyV2
- **Concepts**: Reference Monitors, Access Control Lists, File System Security
- **Tools**: VS Code, Python, RepyV2 Runtime

## 🚀 How to Run

### Prerequisites
- Python 2.7+ or 3.x
- RepyV2 runtime ([Seattle Testbed](https://seattle.poly.edu/))
- `encasementlib.r2py` and `restrictions.default` files

### Running the Reference Monitor
```bash
# Basic usage
python repy.py restrictions.default encasementlib.r2py reference_monitor_ska7048-1.r2py [your_application.r2py]

# Example: Test with a safe application
python repy.py restrictions.default encasementlib.r2py reference_monitor_ska7048-1.r2py safe_app.r2py
