# Introduction

The goal of this page is to provide some troubleshooting guidance for commonly reported user errors. Although Semblans primarily utilizes local versions of its dependencies to maximize compatibility across machines, certain issues may arise, particularly during the Trinity step, that warrant some extra troubleshooting by the user. The following page documents common problems while running Semblans and their solutions.

**If you experience any issues not addressed on this page, please post an issue with a screenshot of the error, as well as data, command(s) that produced it. Thanks!**

# List of Errors, Solutions

## **'Can't locate URI/Escape.pm in @INC (you may need to install the URI::Escape module) ...'**

This error sometimes occurs in Semblans' postprocessing phase, during the final prediction of coding regions and peptides. It arises when the program TransDecoder is unable to locate a non-standard Perl library called **URI::Escape**. Per the TransDecoder installation instructions, the user can enter the following into their terminal to install the library:
```
curl -L https://cpanmin.us | perl - App::cpanminus
cpanm install DB_File
cpanm install URI::Escape
```