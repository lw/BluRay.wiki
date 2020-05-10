# StreamCodingInfo

## Used in...

This object is used by [[ProgramInfo|ProgramInfo]], in the [[Clip Information File|CLPI]].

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
<tr><td> 8 </td><td> Length </td></tr>
<tr><td> 8 </td><td> StreamCodingType </td></tr>
<tr><td> </td><td> if StreamCodingType in {0x01, 0x02, 0x1B, 0xEA}: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FrameRate </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoAspect </td></tr>
<tr><td> 2 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;OCFlag </td></tr>
<tr><td> 17 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if StreamCodingType == 0x24: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FrameRate </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoAspect </td></tr>
<tr><td> 2 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;OCFlag </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;CRFlag </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;DynamicRangeType </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;ColorSpace </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;HDRPlusFlag </td></tr>
<tr><td> 7 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if StreamCodingType in {0x03, 0x04, 0x80, 0x81, 0x82, 0x83, 0x84, 0x85, 0x86, 0xA1, 0xA2}: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;AudioFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;SampleRate </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Language </td></tr>
<tr><td> </td><td> if StreamCodingType in {0x90, 0x91}: </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Language </td></tr>
<tr><td> </td><td> if StreamCodingType in {0x92}: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;CharCode </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Language </td></tr>
</tbody>
</table>

&nbsp;

