# FreeGLUT Setup Guide for Code::Blocks 25.03

This guide explains how to configure **FreeGLUT** with **Code::Blocks 25.03** on Windows using the MinGW compiler.

> **Important:** Run file-copy and editing operations with **Administrator privileges** where required, because some of the target folders are inside `C:\Program Files` and `C:\Windows`.

---

## Requirements

Before starting, make sure you have:

- Windows
- Code::Blocks 25.03
- MinGW included with Code::Blocks
- The `FreeGlut and Code blocks 25.03.zip` file
- Notepad++ (recommended for editing configuration files)

---

# Installation Steps

## Step 1 — Extract the FreeGLUT Package

Extract:

```text
FreeGlut and Code blocks 25.03.zip
```

After extraction, you should have a folder similar to:

```text
FreeGlut and Code blocks 25.03
```

---

## Step 2 — Copy FreeGLUT Header Files

Navigate to:

```text
FreeGlut and Code blocks 25.03\New folder\include\GL
```

Copy **all files** from this folder.

Paste them into:

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32\include\GL
```

If Windows asks for administrator permission, select **Continue**.

---

## Step 3 — Copy 64-bit Library Files

Navigate to:

```text
FreeGlut and Code blocks 25.03\New folder\lib\x64
```

Copy **all files** from this folder.

Paste them into:

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32\lib
```

Select **Continue** if administrator permission is requested.

---

## Step 4 — Copy Additional Library Files

Navigate to:

```text
FreeGlut and Code blocks 25.03\New folder\lib
```

Copy **all files** from this folder.

Paste them into:

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32\lib
```

If Windows asks whether you want to replace existing files, review the files carefully before selecting the appropriate option.

---

## Step 5 — Copy DLL Files

Navigate to:

```text
FreeGlut and Code blocks 25.03\New folder\bin\x64
```

Copy all required DLL files from this folder.

Paste them into:

```text
C:\Windows
```

> **Note:** Modifying `C:\Windows` is a system-level operation. If possible, keeping the required DLL beside your executable or in an appropriate system PATH directory is generally safer. This guide follows the provided setup procedure.

---

# Configure the Code::Blocks GLUT Wizard

## Step 6 — Modify `glut.cbp`

Navigate to:

```text
C:\Program Files\CodeBlocks\share\CodeBlocks\templates
```

Find:

```text
glut.cbp
```

Open the file using **Notepad++**.

Press:

```text
Ctrl + H
```

Use **Find and Replace**.

Find:

```text
glut32
```

Replace with:

```text
freeglut
```

Select **Replace All**.

Save the file.

---

## Step 7 — Modify `wizard.script`

Navigate to:

```text
C:\Program Files\CodeBlocks\share\CodeBlocks\templates\wizard\glut
```

Find:

```text
wizard.script
```

Open it using **Notepad++**.

Press:

```text
Ctrl + H
```

Find:

```text
globals
```

Replace the relevant occurrences with:

```text
freeglut
```

Select **Replace All**.

Save the file.

> **Important:** Before using Replace All, verify the exact occurrences in the file. Do not replace unrelated text accidentally.

---

# Restart Windows

## Step 8 — Restart the Computer

Restart your PC after completing the installation and configuration.

This ensures that the changes are properly recognized by Windows and Code::Blocks.

---

# Create a FreeGLUT Project

## Step 9 — Create a New GLUT Project

After restarting:

1. Open **Code::Blocks**.
2. Go to:

```text
File → New → Project
```

3. Select:

```text
GLUT project
```

4. Click **Next**.
5. Enter your project name.
6. Select your preferred project directory.

For example:

```text
D:\Projects
```

7. Click **Next**.

---

## Select the FreeGLUT Installation Directory

When Code::Blocks asks for the GLUT installation directory, select:

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32
```

Then click:

```text
Next → Finish
```

If Code::Blocks displays a confirmation or warning dialog, select the appropriate option to continue.

---

# Build and Run the Project

After the project has been created:

1. Go to:

```text
View → Manager
```

2. Make sure your project is visible in the **Management** panel.
3. Select the project.
4. Build the project if necessary:

```text
Build → Build
```

5. Run the project:

```text
Build → Run
```

or press:

```text
F9
```

If everything has been configured correctly, the FreeGLUT/OpenGL application should compile and run successfully.

---

# Troubleshooting

## `freeglut.h` Not Found

If you receive an error such as:

```text
fatal error: GL/freeglut.h: No such file or directory
```

Check that the header files were copied to:

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32\include\GL
```

---

## `cannot find -lfreeglut`

If you see:

```text
cannot find -lfreeglut
```

Check that the FreeGLUT library files were copied to:

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32\lib
```

Also verify that the Code::Blocks GLUT template was correctly updated from `glut32` to `freeglut`.

---

## DLL Missing Error

If Windows reports that a FreeGLUT DLL is missing, verify that the required DLL is available to the application.

The original setup procedure places the DLL files in:

```text
C:\Windows
```

Alternatively, the DLL can normally be placed beside the compiled `.exe` file or in a directory included in the system `PATH`.

---

# Final Verification

A successful installation should have the following components available:

### Header Files

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32\include\GL
```

### Library Files

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32\lib
```

### FreeGLUT DLL

Available to Windows/application runtime.

### Code::Blocks Template

```text
C:\Program Files\CodeBlocks\share\CodeBlocks\templates\glut.cbp
```

### GLUT Wizard

```text
C:\Program Files\CodeBlocks\share\CodeBlocks\templates\wizard\glut\wizard.script
```

---

# Conclusion

FreeGLUT is now configured for **Code::Blocks 25.03 with the MinGW x86_64 compiler**.

You can create a new **GLUT Project** from:

```text
File → New → Project → GLUT project
```

Select the MinGW directory:

```text
C:\Program Files\CodeBlocks\MinGW\x86_64-w64-mingw32
```

Then build and run your OpenGL project.

**Setup complete.**