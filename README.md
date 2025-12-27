# CICFlowMeter

CICFlowMeter is an open source tool that generates bidirectional flows from pcap files and extracts features from these flows.

## Prerequisites

Before cloning and setting up the project, ensure you have the following installed:

- **Java**: JDK 8 or higher
- **Gradle**: 8.5 or higher (included via Gradle Wrapper)
- **Maven**: For installing jnetpcap to local repository
- **libpcap**: System library for packet capture (Linux: `libpcap-dev`, Windows: included in jnetpcap package)

### Linux

Install libpcap development libraries:
```bash
sudo apt-get install libpcap-dev  # Ubuntu/Debian
# or
sudo yum install libpcap-devel    # CentOS/RHEL
```

**Verify installation:**
```bash
# Check if libpcap-dev is installed
dpkg -l | grep libpcap-dev  # Ubuntu/Debian
# or
rpm -qa | grep libpcap-devel  # CentOS/RHEL

# Verify libpcap.so is available
ls -la /usr/lib/x86_64-linux-gnu/libpcap.so*
# Should show: libpcap.so -> libpcap.so.0.8 (or similar)
```

## Setup After Cloning

### 1. Install jnetpcap to Local Maven Repository

The jnetpcap library needs to be installed to your local Maven repository before building the project.

**Linux:**
```bash
cd jnetpcap/linux/jnetpcap-1.4.r1425
mvn install:install-file -Dfile=jnetpcap.jar -DgroupId=org.jnetpcap -DartifactId=jnetpcap -Dversion=1.4.1 -Dpackaging=jar
```

**Windows:**
```bash
cd jnetpcap\win\jnetpcap-1.4.r1425
mvn install:install-file -Dfile=jnetpcap.jar -DgroupId=org.jnetpcap -DartifactId=jnetpcap -Dversion=1.4.1 -Dpackaging=jar
```

**Note:** On Linux, you may need `sudo` privileges for Maven installation, or ensure Maven has write access to `~/.m2/repository`.

### 2. Verify System Libraries (Linux only)

Before proceeding, verify that `libpcap-dev` is installed and `libpcap.so` is available:

```bash
# Check if libpcap-dev package is installed
dpkg -l | grep libpcap-dev  # Ubuntu/Debian
# or
rpm -qa | grep libpcap-devel  # CentOS/RHEL

# If not installed, install it:
sudo apt-get install libpcap-dev  # Ubuntu/Debian
# or
sudo yum install libpcap-devel    # CentOS/RHEL

# Verify libpcap.so is available
ls -la /usr/lib/x86_64-linux-gnu/libpcap.so*
# Should show: libpcap.so -> libpcap.so.0.8 (or similar)

# Verify library can be found by the linker
ldconfig -p | grep libpcap
```

The build configuration automatically sets `LD_LIBRARY_PATH` to include the necessary paths, so no manual environment variable setup is required.

## Running the Application

### Using Gradle (Recommended)

**Linux:**
```bash
./gradlew run
```

**Windows:**
```bash
gradlew.bat run
```

The build configuration automatically sets:
- `java.library.path` to the jnetpcap native library directory
- `LD_LIBRARY_PATH` (Linux only) to include system libraries

### Using IntelliJ IDEA

1. Open the project in IntelliJ IDEA
2. Open a Terminal in the IDE
3. Run:
   ```bash
   # Linux (may require sudo for packet capture features)
   ./gradlew run
   
   # Windows
   gradlew.bat run
   ```

### Using Eclipse

1. Import the project into Eclipse
2. Right click `App.java` → Run As → Run Configurations
3. In Arguments tab → VM arguments, add:
   ```
   -Djava.library.path="<path-to-project>/jnetpcap/linux/jnetpcap-1.4.r1425"
   ```
4. Click Run

**Note:** On Linux, you may need to run Eclipse with `sudo` if you plan to use live packet capture features.

## Building Distribution Package

### Using Gradle

**Linux:**
```bash
./gradlew distZip
```

**Windows:**
```bash
gradlew.bat distZip
```

The distribution ZIP file will be created in `build/distributions/`.

### Using Maven (Eclipse)

At the project root:
```bash
mvn package
```

The JAR file will be in `target/`.

## Troubleshooting

### `UnsatisfiedLinkError` or `NoClassDefFoundError: Could not initialize class org.jnetpcap.Pcap`

This error indicates that the native jnetpcap library cannot be loaded. Solutions:

1. **Verify jnetpcap installation:**
   ```bash
   # Check if jnetpcap is in local Maven repository
   ls ~/.m2/repository/org/jnetpcap/jnetpcap/1.4.1/
   ```

2. **Check native library path (Linux):**
   ```bash
   # Verify libjnetpcap.so exists
   ls jnetpcap/linux/jnetpcap-1.4.r1425/libjnetpcap*.so
   
   # Verify libpcap.so is available
   ls /usr/lib/x86_64-linux-gnu/libpcap.so*
   ```

3. **Verify library dependencies (Linux):**
   ```bash
   ldd jnetpcap/linux/jnetpcap-1.4.r1425/libjnetpcap*.so
   ```
   Ensure `libpcap.so` is found (not "not found").

### PCAP File Format Issues

If you encounter errors reading pcap files:
- Ensure the file is in standard `pcap` format (not `pcapng`)
- Convert pcapng to pcap using `editcap`:
  ```bash
  editcap -F pcap input.pcapng output.pcap
  ```

### Permission Denied for Packet Capture

If you see "You don't have permission to perform this capture":
- For offline pcap file processing: No special permissions needed
- For live packet capture: Run with `sudo` or configure capabilities:
  ```bash
  sudo setcap cap_net_raw,cap_net_admin=eip /path/to/java
  ```

## Additional Information

For detailed feature descriptions and citations, see `ReadMe.txt`.

For more information about CICFlowMeter, visit the [project website](https://www.unb.ca/cic/research/applications.html).
