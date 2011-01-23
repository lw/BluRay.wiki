# UOMaskTable

## Used in...

This object is used in [[AppInfoPlayList|AppInfoPlayList]] and [[PlayItem|PlayItem]].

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
<tr><td> 1 </td><td> MenuCall </td></tr>
<tr><td> 1 </td><td> TitleSearch </td></tr>
<tr><td> 1 </td><td> ChapterSearch </td></tr>
<tr><td> 1 </td><td> TimeSearch </td></tr>
<tr><td> 1 </td><td> SkipToNextPoint </td></tr>
<tr><td> 1 </td><td> SkipToPrevPoint </td></tr>
<tr><td> 1 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> Stop </td></tr>
<tr><td> 1 </td><td> PauseOn </td></tr>
<tr><td> 1 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> StillOff </td></tr>
<tr><td> 1 </td><td> ForwardPlay </td></tr>
<tr><td> 1 </td><td> BackwardPlay </td></tr>
<tr><td> 1 </td><td> Resume </td></tr>
<tr><td> 1 </td><td> MoveUpSelectedButton </td></tr>
<tr><td> 1 </td><td> MoveDownSelectedButton </td></tr>
<tr><td> 1 </td><td> MoveLeftSelectedButton </td></tr>
<tr><td> 1 </td><td> MoveRightSelectedButton </td></tr>
<tr><td> 1 </td><td> SelectButton </td></tr>
<tr><td> 1 </td><td> ActivateButton </td></tr>
<tr><td> 1 </td><td> SelectAndActivateButton </td></tr>
<tr><td> 1 </td><td> PrimaryAudioStreamNumberChange </td></tr>
<tr><td> 1 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> AngleNumberChange </td></tr>
<tr><td> 1 </td><td> PopupOn </td></tr>
<tr><td> 1 </td><td> PopupOff </td></tr>
<tr><td> 1 </td><td> PrimaryPGEnableDisable </td></tr>
<tr><td> 1 </td><td> PrimaryPGStreamNumberChange </td></tr>
<tr><td> 1 </td><td> SecondaryVideoEnableDisable </td></tr>
<tr><td> 1 </td><td> SecondaryVideoStreamNumberChange </td></tr>
<tr><td> 1 </td><td> SecondaryAudioEnableDisable </td></tr>
<tr><td> 1 </td><td> SecondaryAudioStreamNumberChange </td></tr>
<tr><td> 1 </td><td> <i>reserved</i> </td></tr>
<tr><td> 1 </td><td> SecondaryPGStreamNumberChange </td></tr>
<tr><td> 30 </td><td> <i>reserved</i> </td></tr>
</tbody>
</table>

## Description of fields

Every field represents an action of the user. If a field contains a value of 1, the corresponding action is prohibited to the user.

&nbsp;

