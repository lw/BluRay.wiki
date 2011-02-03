# MPEG-2 Transport Stream

## Binary format

### Transport Stream

A Transport Stream is a (potentially very long) sequence of Aligned Units (each 6144 bytes long).

### Aligned Unit

An Aligned Unit is a sequence of 32 Source Packets (each 192 bytes long).

The size of an Aligned Unit is the least common multiple between the size of a logical sector of the BD-ROM (2048 bytes) and the size of a Source Packet (192 bytes). It's always recorded on three consecutive logical sectors on the BD-ROM.

### Source Packet

A Source Packet is composed of a TP_extra_header (4 bytes long) and a standard MPEG-2 Transport Packet (188 bytes long).

### TP_extra_header

The Transport Packet extra header is ___ (?).

### Transport Packet

The Transport Packet is a standard MPEG-2 Transport Packet, with the following binary format:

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
<tr><td> 8 </td><td> SyncByte <i>(const value of 0x47)</i> </td></tr>
<tr><td> 1 </td><td> TransportErrorIndicator <i>(also called TEI)</i> </td></tr>
<tr><td> 1 </td><td> PayloadUnitStartIndicator <i>(also called PUSI)</i> </td></tr>
<tr><td> 1 </td><td> TransportPriority </td></tr>
<tr><td> 13 </td><td> PacketID <i>(also called PID)</i> </td></tr>
<tr><td> 2 </td><td> ScramblingControl </td></tr>
<tr><td> 1 </td><td> AdaptationFieldExist </td></tr>
<tr><td> 1 </td><td> PayloadDataExist </td></tr>
<tr><td> 4 </td><td> ContinuityCounter </td></tr>
<tr><td> </td><td> if AdaptationFieldExist == 1: </td></tr>
<tr><td> - </td><td> <b><i>AdaptationField</i></b> </td></tr>
<tr><td> </td><td> if PayloadDataExist == 1: </td></tr>
<tr><td> - </td><td> <b><i>PayloadData</i></b> </td></tr>
</tbody>
</table>

&nbsp;

