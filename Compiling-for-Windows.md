## Requirements

For compiling the Godot-for-OUYA editor and Android template APKs on Windows.

<details> 
  <summary>All Downloads</summary>
OpenJDK 8

https://adoptium.net/temurin/releases/?os=windows&version=8

Android SDK Command Line Tools v8.0

https://dl.google.com/android/repository/commandlinetools-win-9123335_latest.zip

Visual Studio Community 2022

https://visualstudio.microsoft.com/vs/community/

Python 2.7.18 32-bit

https://www.python.org/downloads/release/python-2718/

Pywin32 Python Extension (pywin32-221.win32-py2.7.exe)

https://sourceforge.net/projects/pywin32/files/pywin32/Build%20221/

SCons 2.5.1

https://sourceforge.net/projects/scons/files/scons/2.5.1/scons-2.5.1.zip/download

Godot-for-OUYA Source

https://github.com/bherdm/godot-for-ouya.git
</details>

### JDK 8

Allow the installer to add Java to the environment path. Oracle's JDK 8 also works.

### Android SDK

Recent versions of the Android SDK command line tools require a recent version of Java. To avoid needing two JDKs and two sets of command line tools, use the command line tools version 8.0.

Extract the command line tools with this folder structure:

```
/wherever/Android/sdk/cmdline-tools/latest/bin
/wherever/Android/sdk/cmdline-tools/latest/lib
/wherever/Android/sdk/cmdline-tools/latest/NOTICE.txt
/wherever/Android/sdk/cmdline-tools/latest/source.properties
```

Use Powershell to install the necessary Android SDK components.

```
cd /wherever/Android/sdk/cmdline-tools/bin

./sdkmanager "platforms;android-23" "platform-tools" "build-tools;26.0.1" "ndk;17.2.4988734" "sources;android-23"
```

Accept the licenses.

```
./sdkmanager --licenses
```

https://dl.google.com/android/repository/commandlinetools-win-9123335_latest.zip

    Extract contents to /wherever/Android/sdk/cmdline-tools/latest

### Visual Studio Community 2022

From the Visual Studio Instaler, select the "Desktop development with C++" workload.

In the right panel, also check the optional component "MSVC v140 - VS 2015 C++ build tools"

### Python 2.7.18 32-bit

Allow the installer to add Python to the environment path.

### Pywin32 Python Extension (pywin32-221.win32-py2.7.exe)

This component is optional, but allows for parallel builds (which increase the build speed by a great factor).

### SCons 2.5.1

Extract the zip. Open Powershell with admin access.

```
cd /Downloads/scons-2.5.1

python setup.py install
```

### Environment Variables

From the Windows Start Menu, search "env" and open the result titled "Edit the system environment variables."

Click the Environment Variables button.

Add these variables the user variables:

- ANDROID_JAVA_HOME=/path/to/java 8/Home
- ANDROID_HOME=/path/to/sdk/root
- ANDROID_NDK_ROOT=/path/to/NDK/root
- ANDROID_NDK_HOME=/path/to/NDK/root
- BUILD_REVISION=OUYA

<details> 
  <summary>These were likely already set by the program's installer.</summary>

- JAVA_HOME=/path/to/java 8/

- Path += /path/to/python27
</details>


## Compiling

SCons will not be able to compile from the standard
Windows "Command Prompt" or "Terminal" because SCons and Visual C++ compiler
will not be able to locate environment variables and executables they
need for compilation.

Therefore, you need to start a Visual Studio command prompt. It sets up
environment variables needed by SCons to locate the compiler.
It should be called similar to one of the names below:

- "x64 Native Tools Command Prompt for VS 2022"
- "x64_86 Cross Tools Command Prompt for VS 2022"
- "x86 Native Tools Command Prompt for VS 2022"
- "x86_64 Cross Tools Command Prompt for VS 2022"

If these did not appear in the Start Menu after installing, refer to the official [Godot 2.1 - Compiling for Windows](https://docs.godotengine.org/en/2.1/development/compiling/compiling_for_windows.html) page for additional troubleshooting.

### About the Developer/Tools Command Prompts and the Visual C++ compiler

There is a few things you need to know about these consoles and the
Visual C++ compiler.

Your Visual Studio installation will ship with several Visual C++
compilers, them being more or less identical, however each cl.exe
(Visual C++ compiler) will compile Godot for a different architecture
(32 or 64 bit, ARM compiler is not supported).

The **Developer Command Prompt** will build a 32 bit version of Godot by
using the 32 bit Visual C++ compiler.

**Native Tools** Prompts (mentioned above) are used when you want the
32bit cl.exe to compile a 32 bit executable (x86 Native Tools
Command Prompt). For the 64 bit cl.exe, it will compile a 64 bit
executable (x64 Native Tools Command Prompt).

The **Cross Tools** are used when your Windows is using one architecture
(32 bit, for example) and you need to compile to a different
architecture (64 bit). As you might be familiar, 32 bit Windows can not
run 64 bit executables, but you still might need to compile for them.

### Running SCons

Once inside the **Developer Console/Tools Console Prompt**, go to the
root directory of the engine source code.

<details> 
  <summary>Tip: Parallel Builds</summary>
If you installed "Pywin32 Python Extension," you can append the -j
command to instruct SCons to run parallel builds like this:

```
scons platform=windows -j9
```

In general, it is OK to have at least as many threads compiling Godot as
you have cores in your CPU, if not one or two more, I use -j9
(nine threads) for my 8 core CPU, your mileage may vary.
</details>

#### Windows Editor

```
scons platform=windows
```

#### Android Templates

```
scons platform=android target=debug android_arch=armv7
scons platform=android target=release android_arch=armv7
```

### Running Gradle

After running SCons, compile the Android Template APKs.

```
cd platform/android/java

gradlew build
```