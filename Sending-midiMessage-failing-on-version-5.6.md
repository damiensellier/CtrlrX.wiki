midiMessage must be sent as a memoryBlock not as a LUA table only : 
`panel:sendMidiMessageNow(CtrlrMidiMessage(MemoryBlock({0xB0, 0x0C, CcValue})))`