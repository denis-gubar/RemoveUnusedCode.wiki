# What is **RemoveUnusedCode**?
**RemoveUnusedCode** is a **Visual Studio 2017** extension package written in C#. 

## Overview
I like to solve C++ programming Olympiad problems like from [USACO](http://usaco.org), [LeetCode](https://leetcode.com), [TopCoder](https://www.topcoder.com). The most common approaches to solve such problems is either to write solution from scratch or to use a lot of code snippets to speed up implementation and debugging/testing as a part of source file or standalone file. Using rich template is very handy to make your solution work. It's quite common for judge system to have restrictions on code length or you simply cannot tolerate a mess in a publishing code.
To remove the cost of rich template is to run **RemoveUnusedCode**, recompile/rerun your clean solution and you're ready to publish it!

## Architecture
### Current Implementation

**RemoveUnusedCode** uses `Microsoft.VisualStudio.VCCodeModel` to parse existing C++ active document in **Visual Studio 2017**. Each `VCCodeElement` from `VCCodeModel` of active document is a node in dependency graph. Dependencies A->B are calculated as basic regular expression which searches in text of element A to find B node identifier. BFS graph traverse algorithm starting from method `main` is used to get resolve all cascade dependencies. All changes are done using `ActiveDocument.Object("TextDocument")`. So undo (`Ctrl`+`Z`) is available.

Supported `VCCodeElement` types:
* `vsCMElement.vsCMElementClass`;
* `vsCMElement.vsCMElementEnum`;
* `vsCMElement.vsCMElementFunction`;
* `vsCMElement.vsCMElementMacro`;
* `vsCMElement.vsCMElementStruct`;
* `vsCMElement.vsCMElementTypeDef`;
* `vsCMElement.vsCMElementVariable`

### Possible Extension
* It's very easy to support other Visual Studio native languages (C#, Visual Basic .Net) using appropriate `CodeModel` object type;
* Additional `CodeElement` types can be supported
* Ignoring strings/comments can be added for better dependency recognition
* Multiple source files can be supported

## How to use
1. Download all files into separate folder
2. Open `RemoveUnusedCodeVSPackage.sln` in **Visual Studio 2017**
3. Build Solution
4. Locate `RemoveUnusedCodeVSPackage.vsix`
5. Close all **Visual Studio** instance
6. Install `RemoveUnusedCodeVSPackage.vsix`
7. Run **Visual Studio 2017**
8. Open your C++ project
9. 2 commands under Tools menu are available: "Remove Unused Code" and "Save Debug Info..."
10. "Remove Unused Code" command will update current C++ source file (undo is available)
11. If "Save Debug Info..." command was used and file name either new or exists was entered parsing results are dumped to that file. It's useful if you want to support additional `CodeElement` types and need some debug information
