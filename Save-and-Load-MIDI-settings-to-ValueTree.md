I've just built a method to save and restore all of the MIDI parameters in the MIDI settings box.  To save everyone a bunch of time (and so I can find it later) here's the methods.

Note: I've included the last path that I saved files to here as well.  Just delete this line if you don't need it.

# Save to Value Tree

```
-- Update ValueTree

sessionMidiInDevice = panel:getPropertyString("panelMidiInputDevice")
sessionMidiOutDevice = panel:getPropertyString("panelMidiOutputDevice")
sessionMidiControlDevice = panel:getPropertyString("panelMidiControllerDevice")
sessionMidiInDeviceChannel = panel:getPropertyString("panelMidiInputChannelDevice")
sessionMidiOutDeviceChannel = panel:getPropertyString("panelMidiOutputChannelDevice")
sessionMidiControlDeviceChannel = panel:getPropertyString("panelMidiControllerChannelDevice")
sessionMidiInputFromHost = panel:getPropertyString("panelMidiInputFromHost")
sessionMidiInputFromHostChannel = panel:getPropertyString("panelMidiInputChannelHost")
sessionMidiOutputToHost = panel:getPropertyString("panelMidiOutputToHost")
sessionMidiOutputToHostChannel = panel:getPropertyString("panelMidiOutputChannelHost")
sessionMidiThruH2H = panel:getPropertyString("panelMidiThruH2H")
sessionMidiThruH2HChannel = panel:getPropertyString("panelMidiThruH2HChannelize")
sessionMidiThruH2D = panel:getPropertyString("panelMidiThruH2D")
sessionMidiThruH2DChannel = panel:getPropertyString("panelMidiThruH2DChannelize")
sessionMidiThruD2D = panel:getPropertyString("panelMidiThruD2D")
sessionMidiThruD2DChannel = panel:getPropertyString("panelMidiThruD2DChannelize")
sessionMidiThruD2H = panel:getPropertyString("panelMidiThruD2H")
sessionMidiThruD2HChannel = panel:getPropertyString("panelMidiThruD2HChannelize")


vtSession = ValueTree("vtSession")
vtSession:setProperty("lastPath", savePath, nil)
vtSession:setProperty("midiInDevice", sessionMidiInDevice, nil)
vtSession:setProperty("midiOutDevice", sessionMidiOutDevice, nil)
vtSession:setProperty("midiControlDevice", sessionMidiControlDevice, nil)
vtSession:setProperty("midiInDeviceChannel", sessionMidiInDeviceChannel, nil)
vtSession:setProperty("midiOutDeviceChannel", sessionMidiOutDeviceChannel, nil)
vtSession:setProperty("midiControlDeviceChannel", sessionMidiControlDeviceChannel, nil)
vtSession:setProperty("midiInputFromHost", sessionMidiInputFromHost, nil)
vtSession:setProperty("midiInputFromHostChannel", sessionMidiInputFromHostChannel, nil)
vtSession:setProperty("midiOutputToHost", sessionMidiOutputToHost, nil)
vtSession:setProperty("midiOutputToHostChannel", sessionMidiOutputToHostChannel, nil)
vtSession:setProperty("midiThruH2H", sessionmidiThruH2H, nil)
vtSession:setProperty("midiThruH2HChannel", sessionmidiThruH2HChannel, nil)
vtSession:setProperty("midiThruH2D", sessionmidiThruH2D, nil)
vtSession:setProperty("midiThruH2DChannel", sessionmidiThruH2DChannel, nil)
vtSession:setProperty("midiThruD2D", sessionmidiThruD2D, nil)
vtSession:setProperty("midiThruD2DChannel", sessionmidiThruD2DChannel, nil)
vtSession:setProperty("midiThruD2H", sessionmidiThruD2H, nil)
vtSession:setProperty("midiThruD2HChannel", sessionmidiThruD2HChannel, nil)
```

# Load From ValueTree

```
-- Read From ValueTree

if vtSession:hasProperty("lastPath") then
    savePath = vtSession:getProperty("lastPath")
    panel:getLabelComponent("filePathLabel"):setText (savePath)
else
    savePath = L(File.getSpecialLocation(File.userDocumentsDirectory):getFullPathName())
             if (savePath:sub(-1) ~= '/' and savePath:sub(-1) ~= '\\') then
                savePath = savePath..'/'
            end --if
    panel:getLabelComponent("filePathLabel"):setText (savePath)
end --if

if vtSession:hasProperty("midiInDevice") then
    sessionMidiInDevice = vtSession:getProperty("midiInDevice")
    panel:setPropertyString("panelMidiInputDevice",sessionMidiInDevice)
end --if

if vtSession:hasProperty("midiOutDevice") then
    sessionMidiOutDevice = vtSession:getProperty("midiOutDevice")
    panel:setPropertyString("panelMidiOutputDevice",sessionMidiOutDevice)
end --if

if vtSession:hasProperty("midiControlDevice") then
    sessionMidiControlDevice = vtSession:getProperty("midiControlDevice")
    panel:setPropertyString("panelMidiControllerDevice",sessionMidiControlDevice)
end --if


if vtSession:hasProperty("midiInDeviceChannel") then
    sessionMidiInDeviceChannel = vtSession:getProperty("midiInDeviceChannel")
    panel:setPropertyString("panelMidiInputChannelDevice",sessionMidiInDeviceChannel)
end --if

if vtSession:hasProperty("midiOutDeviceChannel") then
    sessionMidiOutDeviceChannel = vtSession:getProperty("midiOutDeviceChannel")
    panel:setPropertyString("panelMidiOutputChannelDevice",sessionMidiOutDeviceChannel)
end --if

if vtSession:hasProperty("midiControlDeviceChannel") then
    sessionMidiControlDeviceChannel = vtSession:getProperty("midiControlDeviceChannel")
    panel:setPropertyString("panelMidiControllerChannelDevice",sessionMidiControlDeviceChannel)
end --if

if vtSession:hasProperty("midiInputFromHost") then
    sessionMidiInputFromHost = vtSession:getProperty("midiInputFromHost")
    panel:setPropertyString("panelMidiInputFromHost",sessionMidiInputFromHost)
end --if

if vtSession:hasProperty("midiInputFromHostChannel") then
    sessionMidiInputFromHostChannel = vtSession:getProperty("midiInputFromHostChannel")
    panel:setPropertyString("panelMidiInputChannelHost",sessionMidiInputFromHostChannel)
end --if

if vtSession:hasProperty("midiOutputToHost") then
    sessionMidiOutputToHost = vtSession:getProperty("midiOutputToHost")
    panel:setPropertyString("panelMidiOutputToHost",sessionMidiOutputToHost)
end --if

if vtSession:hasProperty("midiOutputToHostChannel") then
    sessionMidiOutputToHostChannel = vtSession:getProperty("midiOutputToHostChannel")
    panel:setPropertyString("panelMidiOutputChannelHost",sessionMidiOutputToHostChannel)
end --if

if vtSession:hasProperty("midiThruH2H") then
    sessionMidiThruH2H = vtSession:getProperty("midiThruH2H")
    panel:setPropertyString("panelMidiThruH2H",sessionMidiThruH2H)
end --if

if vtSession:hasProperty("midiThruH2HChannel") then
    sessionMidiThruH2HChannel = vtSession:getProperty("midiThruH2HChannel")
    panel:setPropertyString("panelMidiThruH2HChannelize",sessionMidiThruH2HChannel)
end --if

if vtSession:hasProperty("midiThruH2D") then
    sessionMidiThruH2D = vtSession:getProperty("midiThruH2D")
    panel:setPropertyString("panelMidiThruH2D",sessionMidiThruH2D)
end --if

if vtSession:hasProperty("midiThruH2DChannel") then
    sessionMidiThruH2DChannel = vtSession:getProperty("midiThruH2DChannel")
    panel:setPropertyString("panelMidiThruH2DChannelize",sessionMidiThruH2DChannel)
end --if

if vtSession:hasProperty("midiThruD2D") then
    sessionMidiThruD2D = vtSession:getProperty("midiThruD2D")
    panel:setPropertyString("panelMidiThruD2D",sessionMidiThruD2D)
end --if

if vtSession:hasProperty("midiThruD2DChannel") then
    sessionMidiThruD2DChannel = vtSession:getProperty("midiThruD2DChannel")
    panel:setPropertyString("panelMidiThruD2DChannelize",sessionMidiThruD2DChannel)
end --if

if vtSession:hasProperty("midiThruD2H") then
    sessionMidiThruD2H = vtSession:getProperty("midiThruD2H")
    panel:setPropertyString("panelMidiThruD2H",sessionMidiThruD2H)
end --if

if vtSession:hasProperty("midiThruD2HChannel") then
    sessionMidiThruD2HChannel = vtSession:getProperty("midiThruD2HChannel")
    panel:setPropertyString("panelMidiThruD2HChannelize",sessionMidiThruD2HChannel)
end --if

```
