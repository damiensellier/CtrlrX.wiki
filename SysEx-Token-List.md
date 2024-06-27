Here is the list of different tokens with sysex messages (xx, y,ls,LS, ms,MS, r1,z5 etc) :<br>
<br>
if (s == "xx"){return (ByteValue);}<br>
if (s.endsWith("y") && !s.startsWith("y")){return (ByteChannel4Bit);}<br>
if (s.startsWith("k") || s.startsWith("p") || s.startsWith("n") || s.startsWith("o")){return (GlobalVariable);}<br>
if (s.startsWith("z")){return (ChecksumRolandJP8080);}<br>
if (s.startsWith("w")){return (ChecksumWaldorfRackAttack);}<br>
if (s.startsWith("u")){return (LUAToken);}<br>
if (s.startsWith ("v")){return (FormulaToken);}<br>
if (s == "yy"){return (ByteChannel);}<br>
if (s == "LS"){return (LSB7bitValue);}<br>
if (s == "MS"){return (MSB7bitValue);}<br>
if (s == "ii"){return (Ignore);}<br>
if (s == "ls"){return (LSB4bitValue);}<br>
if (s == "ms"){return (MSB4bitValue);}<br>
if (s == "r1"){return (RolandSplitByte1);}<br>
if (s == "r2"){return (RolandSplitByte2);}<br>
if (s == "r3"){return (RolandSplitByte3);}<br>
if (s == "r4"){return (RolandSplitByte4);}<br>
if (s == "tp"){return (CurrentProgram);}<br>
if (s == "tb"){return (CurrentBank);}<br>