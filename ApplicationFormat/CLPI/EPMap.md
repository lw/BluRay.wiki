# EPMap

EPMap stands for Entry Point Map.

## Used in...

This object is used by [[CPI|CPI]], in the [[Clip Information File|CLPI]].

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
<tr><td> 8 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> NumberOfStreamPIDEntries </td></tr>
<tr><td> </td><td> for 1..NumberOfStreamPIDEntries: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;StreamPID </td></tr>
<tr><td> 10 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;EPStreamType </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfEPCoarseEntries </td></tr>
<tr><td> 18 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfEPFineEntries </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;EPMapForOneStreamPIDStartAddress </td></tr>

<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfStreamPIDEntries: </td></tr>
<tr><td colspan="2"><i> Starting at byte EPMapForOneStreamPIDStartAddress <i></td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;EPFineTableStartAddress </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfEPCoarseEntries: </td></tr>
<tr><td> 18 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RefToEPFineID </td></tr>
<tr><td> 14 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PTSEPCoarse </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SPNEPCoarse </td></tr>

<tr><td colspan="2"><i> Starting at byte EPFineTableStartAddress <i></td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfEPFineEntries: </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ReservedEPFine <i>(also called IsAngleChangePoint)</i> </td></tr>
<tr><td> 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IEndPositionOffset </td></tr>
<tr><td> 11 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PTSEPFine </td></tr>
<tr><td> 17 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SPNEPFine </td></tr>
</tbody>
</table>

&nbsp;

