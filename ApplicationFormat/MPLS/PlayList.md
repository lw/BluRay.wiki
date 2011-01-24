# PlayList

## Used in...

This object is used in the [[Movie PlayList File|MPLS]].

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
<tr><td> 16 </td><td> <i>reserved</i> </td></tr>
<tr><td> 16 </td><td> NumberOfPlayItems </td></tr>
<tr><td> 16 </td><td> NumberOfSubPaths </td></tr>
<tr><td> </td><td> for 1..NumberOfPlayItems: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[PlayItem|PlayItem]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfSubPaths: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[SubPath|SubPath]]</i></b> </td></tr>
</tbody>
</table>

&nbsp;

