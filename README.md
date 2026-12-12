<h1 align="center">Reclass Net - .NET Assembly Class Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7c3aed?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Reclass Net - .NET assembly editor, class browser, metadata rules, managed DLL editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Reclass Net on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Open the Setup Guide</h2>

<p align="center">
  <a href="https://commitnet.github.io/reclass-net/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Reclass Net

Reclass Net is a Windows tool from Reclass Net for rebuilding and editing .NET assemblies, classes and metadata through a tree-based project model. It loads managed DLL and EXE files, lets you restructure types and fields, and writes changes back to disk.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 8 GB |
| GPU | DirectX 10 capable | DirectX 11 capable |
| Storage | 200 MB free | 1 GB free SSD |
| Runtime | .NET Framework 4.7.2 | .NET Framework 4.8 |

## Recipes

### Recipe 1: Load an assembly into a new project

Open a managed DLL or EXE and start inspecting its type tree.

1. Click **File > New Project**.
2. In the dialog, browse to your `.dll` or `.exe` and select it.
3. Confirm the target framework shown and click **Open**.
4. Expand the assembly node in the left tree to see namespaces and types.

**Gotcha:** Assemblies compiled with ReadyToRun or mixed-mode native code may fail to load, so test with a pure managed build first.

### Recipe 2: Add a new class to a namespace

Insert a type into an existing namespace without touching other definitions.

1. Right-click the target namespace node and choose **Add Class**.
2. Enter the class name and pick the base type from the dropdown.
3. Set access modifiers in the properties pane.
4. Click **Apply** to commit the node to the project tree.
​
**Gotcha:** A class name that collides with an existing type in the same namespace is rejected at apply time, not at entry time.

### Recipe 3: Rename a field and update references

Rename a field and let the tool patch member references inside the assembly.

1. Select the field node in the tree.
2. Press **F2** or right-click and choose **Rename**.
3. Type the new name and press **Enter**.
4. Review the reference list in the confirmation dialog and click **Update All**.

**Gotcha:** References via reflection strings are not rewritten, so grep the assembly for the old name afterward.

### Recipe 4: Edit method metadata attributes

Change method flags such as visibility or virtual status on an existing method.

1. Expand the type node and select the method.
2. Open the **Metadata** tab in the properties panel.
3. Toggle the attributes you need (for example Public, Virtual, Static).
4. Click **Save Changes** to write the flags into the project.

**Gotcha:** Flipping Static on an instance method that uses `this` leaves invalid IL, and the assembly will fail verification.

### Recipe 5: Export a modified assembly

Write the edited project back out as a usable .NET binary.

1. Choose **File > Export Assembly**.
2. Pick the output folder and file name.
3. Select the target framework version for the saved metadata.
4. Click **Export** and wait for the write pass to finish.

**Gotcha:** Export overwrites silently if the file name already exists, so use a fresh output folder per revision.

### Recipe 6: Diff two project revisions

Compare an edited project against the original assembly to see what changed.

1. Open the edited project.
2. Click **Tools > Compare With Assembly**.
3. Select the original DLL or EXE as the baseline.
4. Read the change list grouped by namespace, type and member.

**Gotcha:** The diff reports structural metadata changes only, so body-level IL differences do not appear in the list.

## FAQ

### Can Reclass Net edit assemblies that are strong-name signed?
​
Editing invalidates the signature, so Reclass Net exports an unsigned assembly. Re-sign with your own key using a separate signing step after export.

### Does Reclass Net disassemble method bodies to IL?

It shows method metadata and signatures in the tree. For full IL body editing and disassembly, pair it with a dedicated IL editor on the exported file.

### Which .NET Framework versions can Reclass Net target on export?

Export targets the framework versions offered in the Export Assembly dialog, covering common .NET Framework releases. Assemblies built against .NET Core or .NET 5+ metadata need conversion first.

### What happens to custom attributes when I restructure classes?

Custom attributes attached to moved or renamed members are carried with the node when references resolve. Attributes pointing at removed members are dropped, and the export log lists them.
​
## Notes

Reclass Net is a project name referenced here for identification. Windows and .NET are trademarks of Microsoft Corporation. Other product and company names mentioned belong to their respective owners. Feature behavior depends on the assembly version you load.

<!-- m:aa613e5891 -->
