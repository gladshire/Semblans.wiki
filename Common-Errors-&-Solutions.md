# Common Errors & Solutions

The goal of this page is to provide some troubleshooting guidance for commonly reported user errors. Although Semblans primarily utilizes local versions of its dependencies to maximize compatibility across machines, certain issues may arise, particularly during the Trinity step, that warrant some extra troubleshooting by the user. The following page documents common problems while running Semblans and their solutions:

## **'Can't locate URI/Escape.pm in @INC (you may need to install the URI::Escape module) ...'**

This error has been know to occur during Semblans' prediction of coding regions and peptides while running postprocessing of an assembly. This is due to the program TransDecoder being unable to locate a non-standard Perl library called **URI::Escape**. Per the TransDecoder installation instructions, the user can enter the following into their terminal to install the library:
```
curl -L https://cpanmin.us | perl - App::cpanminus
cpanm install DB_File
cpanm install URI::Escape
```

##  **