# MovieObjects

## Used in...

This object is used in the [[MovieObject File|MOBJ]].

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
<tr><td> 32 </td><td> <i>reserved</i> </td></tr>
<tr><td> 16 </td><td> NumberOfMobjs </td></tr>
<tr><td> </td><td> for 1..NumberOfMobjs: </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;ResumeIntentionFlag </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;MenuCallMask </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;TitleSearchMask </td></tr>
<tr><td> 13 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfNavigationCommands </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfNavigationCommands: </td></tr>
<tr><td> 96 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[NavigationCommand|NavigationCommand]]</i></b> </td></tr>
</tbody>
</table>

&nbsp;

