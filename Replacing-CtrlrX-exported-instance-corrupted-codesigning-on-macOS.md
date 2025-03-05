`codesign -f -s - CtrlrX.vst3` for local ad-hoc signing

Let's break down the command codesign -f -s - /Users/damien/Library/Audio/Plug-Ins/VST3/exptestid.vst3:

codesign: This is the command-line tool itself.
-f: This option means "force." It tells codesign to replace any existing signature with the new one. If a previous signature exists, it will be overwritten.
-s -: This option specifies the signing identity. In this case, - means "ad-hoc signing." Ad-hoc signing is a way to sign code without a proper code-signing certificate from Apple. It's often used for development, testing, or personal use. Ad-hoc signatures don't provide the same level of trust as a certificate-based signature.
CtrlrX.vst3 : Followed by the path to file to codesign.