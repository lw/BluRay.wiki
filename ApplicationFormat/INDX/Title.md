# Title

## Used in...

This object is used by [[Indexes|Indexes]], in the [[Index Table File|INDX]].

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
<tr><td> 2 </td><td> ObjectType </td></tr>
<tr><td> 2 </td><td> AccessType </td></tr>
<tr><td> 28 </td><td> <i>reserved</i> </td></tr>
<tr><td> 2 </td><td> PlaybackType </td></tr>
<tr><td> 14 </td><td> <i>reserved</i> </td></tr>
<tr><td> </td><td> if ObjectType == 1: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToMovieObjectID </td></tr>
<tr><td> 32 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> else: </td></tr>
<tr><td> 8 * 5 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToBDJObjectID </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
</tbody>
</table>

## Description of fields

### ObjectType

It can have the following values:

 *	<b>1</b>: HDMV Object,
 *	<b>2</b>: BD-J Object.

### AccessType

It's not present if the Title is the FirstPlaybackTitle or the TopMenuTitle. In these cases it's substituted by two <i>reserved<i> bits.

### PlaybackType

It can have the following values:

 *	<b>0</b>: HDMV movie,
 *	<b>1</b>: HDMV interactive,
 *	<b>2</b>: BD-J movie,
 *	<b>3</b>: BD-J interactive.

&nbsp;

