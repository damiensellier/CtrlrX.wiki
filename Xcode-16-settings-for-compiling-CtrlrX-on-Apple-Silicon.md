# Projucer custom settings

**Valid Architecture : arm64**

**C++ version : C++ 14**

# Xcode custom settings
**build settings > "Deployment location" > "No"**


Last required procedure if binaries won't load into your DAW: 
Terminal command to code-sign the binary ad-hoc :  `codesign -f -s - CtrlrX.vst3`