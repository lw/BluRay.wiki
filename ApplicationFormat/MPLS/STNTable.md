# STNTable

## Used in...

This object is used by [[PlayItem|PlayItem]], in the [[Movie PlayList File|MPLS]].

## Binary format

STN stands for STream Number.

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
<tr><td> 16 </td><td> Length </td></tr>
<tr><td> 16 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> NumberOfPrimaryVideoStreamEntries </td></tr>
<tr><td> 8 </td><td> NumberOfPrimaryAudioStreamEntries </td></tr>
<tr><td> 8 </td><td> NumberOfPrimaryPGStreamEntries </td></tr>
<tr><td> 8 </td><td> NumberOfPrimaryIGStreamEntries </td></tr>
<tr><td> 8 </td><td> NumberOfSecondaryAudioStreamEntries </td></tr>
<tr><td> 8 </td><td> NumberOfSecondaryVideoStreamEntries </td></tr>
<tr><td> 8 </td><td> NumberOfPIPPGStreamEntries </td></tr>
<tr><td> 8 </td><td> NumberOfDVStreamEntries </td></tr>
<tr><td> 32 </td><td> <i>reserved</i> </td></tr>
<tr><td> </td><td> for 1..NumberOfPrimaryVideoStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfPrimaryAudioStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfPrimaryPGStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfSecondaryPGStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfPrimaryIGStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfSecondaryAudioStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfSecondaryVideoStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfPIPPGStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
<tr><td> </td><td> for 1..NumberOfDVStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamEntry|StreamEntry]]</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>[[StreamAttributes|StreamAttributes]]</i></b> </td></tr>
</tbody>
</table>

&nbsp;

