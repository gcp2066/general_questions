# general_questions

## Fix: Docker Desktop "cannot install the Intel (x64) version on ARM64 Windows"

### Problem

When trying to install Docker Desktop on a **Lenovo Yoga 7x (Snapdragon X Elite)** or any other ARM64 Windows device, you may see the following error:

> **Error: cannot install the Intel (x64) version of Docker Desktop on ARM64 Windows**

This happens because the default Docker Desktop download link on the Docker website provides the **Intel/AMD x64** installer, which is incompatible with ARM64 processors (e.g., Snapdragon X Elite, Snapdragon 8cx).

### Solution

Download and install the **ARM64-specific** version of Docker Desktop for Windows:

1. Go to the Docker Desktop release page:  
   https://docs.docker.com/desktop/release-notes/

2. Find the latest release and download the **Windows ARM64** installer (the file name typically looks like `Docker Desktop Installer.arm64.exe`).

   Alternatively, you can download the latest ARM64 build directly:  
   https://desktop.docker.com/win/main/arm64/Docker%20Desktop%20Installer.exe

3. Run the ARM64 installer and follow the on-screen instructions.

### Notes

- The Snapdragon X Elite (and other Qualcomm Snapdragon processors) use the **ARM64** architecture — they are **not** compatible with x64 (Intel/AMD) binaries that lack ARM64 support.
- Docker Desktop has supported ARM64 Windows natively since version 4.15. Make sure you are installing version 4.15 or later.
- After installation, Docker Desktop on ARM64 Windows supports running both `linux/arm64` and (via emulation) `linux/amd64` containers.
