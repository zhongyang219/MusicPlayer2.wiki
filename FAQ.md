**[简体中文](常见问题) | English**

## FAQ

* It prompts that `MSVC*.dll`, VCRUNTIME*.dll, or other similar dll files  is missing at startup.

  MusicPlayer2 relies on the Microsoft Visual C++ runtime environment. If the program prompts "Cannot find MSVC*.dll" or other similar dll files when the program starts, please click the link below to download and install the Microsoft Visual C++ runtime environment.

  [Latest supported Visual C++ Redistributable downloads | Microsoft Docs](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

* It prompts that `api-ms-win-*.dll` is missing when starting under Windows7.

  <img src="./images/image136.jpg" style="zoom:80%;" />

  This problem is caused by the addition of System Media Transport Controls in version 2.74. Please [click here](https://github.com/zhongyang219/MusicPlayer2/files/8060239/Missing.dlls.for.MusicPlayer2.zip) to download the missing dll files, and copy the corresponding version of the dll according to the Windows version to the directory where the main program of MusicPlayer2 is located.