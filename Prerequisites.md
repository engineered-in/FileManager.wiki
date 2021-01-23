# Setup the Prerequisites

1. Open the windows `Command Prompt`
2. Copy and paste the following three lines into the Command Prompt and hit `Enter` key

```sh
powershell -command Invoke-WebRequest https://github.com/engineered-in/FileManager/releases/latest/download/Utils.zip -OutFile "%temp%\Utils.zip"
powershell -command Expand-Archive "%temp%\Utils.zip" -DestinationPath "%localappdata%" -Force
%localappdata%/Utils/du.exe
echo "FileManager > Prerequisite Setup Successful! > ☺" & timeout 5 > NUL & exit
```
3. Accept the terms for du.exe (Disk Usage)

# What will be downloaded?

| Id. | Prerequisite                                                                                                                | Description                      | Publisher   |
|-----|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------|-------------|
| 1.  | <a href="https://docs.microsoft.com/en-us/sysinternals/downloads/du" target="_blank">du.exe</a>                             | Disk Usage                       | Microsoft   |
| 2.  | <a href="https://docs.microsoft.com/en-us/troubleshoot/windows-server/windows-security/fciv-availability-and-description" target="_blank">fciv.exe</a> | File Checksum Integrity Verifier | Microsoft   |
| 3.  | <a href="https://www.7-zip.org/" target="_blank">7z.exe</a>                                                                 | 7-Zip                            | Open Source |
| 4.  | <a href="https://en.wikipedia.org/wiki/7-Zip"  target="_blank">7z.dll</a>                                                   | 7-Zip                            | Open Source |


