#Coding Conventions and Guidelines.

## Introduction

Here some convention.

## Development

Use always braces, even with "if" instructions with one statement.

To mark something in the code use Utils::TODO_THIS_RELEASE() function.
Before releasing the function definition will be commented, just to be sure that no marks remain.

## Commit

Before committing reformat the code using astyle, with the script "format_source.sh" in the root of the source folder.

## Release
There are scripts to make a tag, build a source tarball with the correct name and build a Windows installation.
The Linux scripts make use of an environment variable. the Windows script must be modified writing the correct folders.
The scripts are in "install_script" in the root folder.

## Creating new versions
After a release always increment version number and restore the SNAPSHOT status.
Versions are located in xmlEdit.h file and in some other file. Follow the "doc/release_checklist.txt" document to update all the relevant files.
