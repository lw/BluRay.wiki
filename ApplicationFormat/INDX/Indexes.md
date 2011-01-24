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
<tr><td> 2 </td><td> FirstPlayback.ObjectType </td></tr>
<tr><td> 30 </td><td> <i>reserved</i> </td></tr>
<tr><td> 2 </td><td> FirstPlayback.PlaybackType </td></tr>
<tr><td> 14 </td><td> <i>reserved</i> </td></tr>
<tr><td> 48 </td><td> FirstPlayback.BDJObject or FirstPlayback.HDMVObject </td></tr>
<tr><td> 2 </td><td> TopMenu.ObjectType </td></tr>
<tr><td> 30 </td><td> <i>reserved</i> </td></tr>
<tr><td> 2 </td><td> TopMenu.PlaybackType </td></tr>
<tr><td> 14 </td><td> <i>reserved</i> </td></tr>
<tr><td> 48 </td><td> TopMenu.BDJObject or TopMenu.HDMVObject </td></tr>
<tr><td> 16 </td><td> NumberOfTitles </td></tr>
<tr><td> </td><td> for 1..NumberOfTitles: </td></tr>
<tr><td> 2 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Title[i].ObjectType </td></tr>
<tr><td> 2 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Title[i].AccessType </td></tr>
<tr><td> 28 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 2 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Title[i].PlaybackType </td></tr>
<tr><td> 14 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 48 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Title[i].BDJObject or Title[i].HDMVObject </td></tr>
</tbody>
</table>

&nbsp;

