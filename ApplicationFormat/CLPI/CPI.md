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
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[EPMap|EPMap]]</i></b> </td></tr>
</tbody>
</table>

&nbsp;

