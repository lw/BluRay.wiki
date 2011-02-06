# Indexes

## Used in...

This object is used in the [[Index Table File|INDX]].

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
<tr><td> - </td><td> [[FirstPlaybackTitle|Title]] </td></tr>
<tr><td> - </td><td> [[TopMenuTitle|Title]] </td></tr>
<tr><td> 16 </td><td> NumberOfTitles </td></tr>
<tr><td> </td><td> for 1..NumberOfTitles: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;[[Title|Title]] </td></tr>
</tbody>
</table>

&nbsp;

