# SubPath

## Used in...

This object is used by [[PlayList|PlayList]], in the [[Movie PlayList File|MPLS]].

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
<tr><td> 8 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> SubPathType </td></tr>
<tr><td> 15 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> IsRepeatSubPath </td></tr>
<tr><td> 8 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> NumberOfSubPlayItems </td></tr>
<tr><td> </td><td> for 1..NumberOfSubPlayItems: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[SubPlayItem|SubPlayItem]]</i></b> </td></tr>
</tbody>
</table>

&nbsp;

## Description of fields

### SubPathType 

It can have the following values:

 *	<b>0x02</b>: Primary audio presentation path of the Browsable slideshow,
 *	<b>0x03</b>: Interactive Graphics presentation menu,
 *	<b>0x04</b>: Text subtitle presentation path, 
 *	<b>0x04</b>: ,
 *	<b>0x04</b>: ,
 *	<b>0x04</b>: ,
 *	<b>0x04</b>: ,
 *	<b>0x04</b>: ,
 *	<b>0x04</b>: ,
 *	<b>0x04</b>: ,
 *	<b>0x04</b>: ,