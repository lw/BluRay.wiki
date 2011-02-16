# Clip Information File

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
<tr><td colspan="2"><i> Starting at byte zero <i></td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator </td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator2 <i>(also called VersionNumber)</i> </td></tr>
<tr><td> 32 </td><td> SequenceInfoStartAddress </td></tr>
<tr><td> 32 </td><td> ProgramInfoStartAddress </td></tr>
<tr><td> 32 </td><td> CPIStartAddress </td></tr>
<tr><td> 32 </td><td> ClipMarkStartAddress </td></tr>
<tr><td> 32 </td><td> ExtensionDataStartAddress <i>(may be zero)</i> </td></tr>
<tr><td> 96 </td><td> <i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>[[ClipInfo|ClipInfo]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte SequenceInfoStartAddress <i></td></tr>
<tr><td> - </td><td> <b><i>[[SequenceInfo|SequenceInfo]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte ProgramInfoStartAddress <i></td></tr>
<tr><td> - </td><td> <b><i>[[ProgramInfo|ProgramInfo]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte CPIInfoStartAddress <i></td></tr>
<tr><td> - </td><td> <b><i>[[CPI|CPI]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte ClipMarkStartAddress <i></td></tr>
<tr><td> - </td><td> <b><i>[[ClipMark|ClipMark]]</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte ExtensionDataStartAddress <i></td></tr>
<tr><td> </td><td> if ExtensionDataStartAddress != 0: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[ExtensionData|ExtensionData]]</i></b> </td></tr>
</tbody>
</table>

&nbsp;

