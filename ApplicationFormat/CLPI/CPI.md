# CPI

CPI stands for Characteristic Point Information.

## Used in...

This object is used in the [[Clip Information File|CLPI]].

## Binary format

<table width="100%">

<col width="100px" />
<col />

<thead>
<tr>
<td><b> Size </b></td>
<td><b> Description </b></td>
</tr>
</thead>

<tbody>
<tr><td> 32 </td><td> Length </td></tr>
<tr><td> </td><td> if Length != 0: </td></tr>
<tr><td> 12 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;CPIType </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfStreamPIDEntries </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfStreamPIDEntries: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;StreamPID </td></tr>
<tr><td> 10 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EPStreamType </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NumberOfEPCoarseEntries </td></tr>
<tr><td> 18 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NumberOfEPFineEntries </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EPMapForOneStreamPIDStartAddress </td></tr>

<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfStreamPIDEntries: </td></tr>
<tr><td colspan="2"><i> Starting at byte EPMapForOneStreamPIDStartAddress <i></td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EPFineTableStartAddress </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfEPCoarseEntries: </td></tr>
<tr><td> 18 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RefToEPFineID </td></tr>
<tr><td> 14 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PTSEPCoarse </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SPNEPCoarse </td></tr>

<tr><td colspan="2"><i> Starting at byte EPFineTableStartAddress <i></td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfEPFineEntries: </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReservedEPFine <i>(also called IsAngleChangePoint)</i> </td></tr>
<tr><td> 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IEndPositionOffset </td></tr>
<tr><td> 11 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PTSEPFine </td></tr>
<tr><td> 17 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SPNEPFine </td></tr>
</tbody>
</table>

## Description of fields

### EPMap

EPMap stands for Entry Point Map.

This section starts right after CPIType (that is Position + 2, if Length != 0).

It provides PTS - SPN (Presentation Time Stamp - Source Packet Number) pairs for the associated stream, that are guaranteed to fullfil these properties:

 *	for video, it's the start of a sequence header + I frame or SPS + I / IDR frame,
 *	for audio, it's the start of a PES packet;
 *	for PG/IG, it's the start of a PGS/IGS segment with complete display set.

So, those are points where it's possible to start decoding.

Both PTS and SPN of an Entry Point are defined by a coarse value and a fine value.

A PTS is 33 bits long. The coarse value defines the bits from 0 to 13 (starting with the most significant) and the fine value defines the bits from 13 to 23 (eventually overwriting part of the coarse value).

A SPN is 32 bits long. The coarse value defines the bits from 0 to 31 (starting with the most significant) and the fine value defines the bits from 15 to 31 (eventually overwriting part of the coarse value).

### EPMapForOneStreamPIDStartAddress

This address is relative to the position of the EPMap, so, relatively to the file, it equals the address Position + 2 + EPMapForOneStreamStartAddress.

### EPMapForOneStreamPID

There is one of these sections for each StreamPID, and it starts at the corresponding EPMapForOneStreamPIDStartAddress.

### EPFineTableStartAddress

This address is relative to the position of the EPMapForOneStreamPID, so, relatively to the file, it equals the address Position + 2 + EPMapForOneStreamStartAddress + EPFineTableStartAddress.

&nbsp;

