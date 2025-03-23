Remove Quarantine Attribute Using Terminal: macOS may label applications downloaded from the internet with a quarantine attribute, leading to the “damaged” error. You can remove this attribute using the Terminal:

• Open the Terminal application.

• Type the following command, but don’t press Enter yet:
`xattr -cr `

• After typing the command, drag and drop the “CtrlrX v5.6.30.2.app” into the Terminal window. This will automatically insert the app’s file path.

• Press Enter to execute the command.

This command clears the extended attributes, including the quarantine flag, from the application.