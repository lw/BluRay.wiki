# ExtensionData

## Used in...

This object is used in the [[Movie PlayList File|MPLS]] and in the [[Clip Information File|CLPI]].

## Binary Format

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
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;DataBlockStartAddress </td></tr>
<tr><td> 24 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfExtDataEntries </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfExtDataEntries: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ExtDataType </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ExtDataVersion </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ExtDataStartAddress </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ExtDataLength </td></tr>

<tr><td colspan="2"><i> Starting at byte DataBlockStartAddress <i></td></tr>
<tr><td> * </td><td> &nbsp;&nbsp;&nbsp;&nbsp;ExtDataEntries </td></tr>
</tbody>
</table>

\* = until the end of the object is reached, that is (Position + Length - DataBlockStartAddress) * 8 bits.

&nbsp;

