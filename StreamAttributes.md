# StreamAttributes

## Used in...

This object is used in [[STNTable]].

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
<tr><td> </td><td>if StreamCodingType in {0x02, 0x1B, 0xEA}: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FrameRate </td></tr>
<tr><td> </td><td>if StreamCodingType in {0x80, 0x81, 0x82, 0x83, 0x84, 0x85, 0x86, 0xA1, 0xA2}: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;AudioFormat </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;SampleRate </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Language </td></tr>
<tr><td> </td><td>if StreamCodingType in {0x90, 0x91}: </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Language </td></tr>
<tr><td> </td><td>if StreamCodingType in {0x92}: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;CharCode </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;Language </td></tr>
</tbody>
</table>

Meaning of StreamCodingType:

* Value 0x02: MPEG-2 video stream,
* Value 0x1B: MPEG-4 AVC video stream,
* Value 0xEA: SMTPE VC-1 video stream,
* Value 0x80: LPCM audio stream <i>(primary audio)</i>,
* Value 0x81: Dolby Digital audio stream <i>(primary audio)</i>,
* Value 0x82: DTS audio stream <i>(primary audio)</i>,
* Value 0x83: Dolby Digital TrueHD audio stream <i>(primary audio)</i>,
* Value 0x84: Dolby Digital Plus audio stream <i>(primary audio)</i>,
* Value 0x85: DTS-HD High Resolution Audio audio stream <i>(primary audio)</i>,
* Value 0x86: DTS-HD Master Audio audio stream <i>(primary audio)</i>,
* Value 0xA1: Dolby Digital Plus audio stream <i>(secondary audio)</i>,
* Value 0xA2: DTS-HD audio stream <i>(secondary audio)</i>,
* Value 0x90: Presentation Graphics stream,
* Value 0x91: Interactive Graphics stream,
* Value 0x92: Text Subtitle stream.

Meaning of VideoFormat:

* Value 0x01: 480i,
* Value 0x02: 576i,
* Value 0x03: 480p,
* Value 0x04: 1080i,
* Value 0x05: 720p,
* Value 0x06: 1080p,
* Value 0x07: 576p.

Meaning of FrameRate:

* Value 0x01: 24000/1001 FPS,
* Value 0x02: 24 FPS,
* Value 0x03: 25 FPS,
* Value 0x04: 30000/1001 FPS,
* Value 0x06: 50 FPS,
* Value 0x07: 60000/1001 FPS.

Meaning of AudioFormat:

* Value 0x01: mono,
* Value 0x03: stereo,
* Value 0x06: multichannel,
* Value 0x0C: stereo and multichannel.

Meaning of SampleRate:

* Value 0x01: 48 KHz,
* Value 0x04: 96 KHz,
* Value 0x05: 192 KHz,
* Value 0x0C: 48 & 192 KHz,
* Value 0x0E: 48 & 96 KHz.

