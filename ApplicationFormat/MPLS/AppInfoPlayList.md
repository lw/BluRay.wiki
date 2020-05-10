# AppInfoPlayList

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
<tr><td> 8 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> PlaybackType </td></tr>
<tr><td> </td><td> if PlaybackType == 0x02 || PlaybackType == 0x03: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;PlaybackCount </td></tr>
<tr><td> </td><td> else:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>[[UOMaskTable|UOMaskTable]]</i></b> </td></tr>
<tr><td> 1 </td><td> RandomAccessFlag </td></tr>
<tr><td> 1 </td><td> AudioMixFlag </td></tr>
<tr><td> 1 </td><td> LosslessBypassFlag </td></tr>
<tr><td> 1 </td><td> MVCBaseViewRFlag </td></tr>
<tr><td> 1 </td><td> SDRConversionNotificationFlag </td></tr>
<tr><td> 11 </td><td> <i>reserved</i> </td></tr>
</tbody>
</table>

&nbsp;

