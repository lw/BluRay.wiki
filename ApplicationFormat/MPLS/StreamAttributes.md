# StreamAttributes

## Used in...

This object is used by [[STNTable|STNTable]], in the [[Movie PlayList File|MPLS]].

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
<tr><td> </td><td> if StreamCodingType in {0x01, 0x02, 0x1B, 0x20, 0xEA}: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FrameRate </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if StreamCodingType == 0x24: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FrameRate </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;DynamicRangeType </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;ColorSpace </td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;CRFlag</td></tr>
<tr><td> 1 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;HDRPlusFlag </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if StreamCodingType in {0x03, 0x04, 0x80, 0x81, 0x82, 0x83, 0x84, 0x85, 0x86}: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;AudioFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;SampleRate </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;LanguageCode </td></tr>
<tr><td> </td><td> if StreamCodingType in {0x90, 0x91}: </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;LanguageCode </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> if StreamCodingType in {0x92}: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;CharacterCode </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;LanguageCode </td></tr>
<tr><td> </td><td> if StreamCodingType in {0xA1, 0xA2}: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;AudioFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;SampleRate </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;LanguageCode </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfPrimaryAudioRefs </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..(NumberOfPrimaryAudioRefs-1): </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PrimaryAudioRef </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;if NumberOfPrimaryAudioRefs%2 != 0:&nbsp;&nbsp;// IS ODD NUMBERED </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>

<tr><td> </td><td> if Stream in {"SecondaryVideoStreamEntry"} && StreamCodingType in {0x01, 0x02, 0x1B, 0x20, 0xEA}: </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;VideoFormat </td></tr>
<tr><td> 4 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;FrameRate </td></tr>
<tr><td> 8 * 3 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>

<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfSecondaryAudioRefs </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>

<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..(NumberOfSecondaryAudioRefs-1): </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SecondaryAudioRef </td></tr>

<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;if NumberOfSecondaryAudioRefs%2 != 0:&nbsp;&nbsp;// IS ODD NUMBERED </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>

<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfPIPPGRefs </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>

<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..(NumberOfPIPPGRefs-1): </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NumberOfPIPPGRef </td></tr>

<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;if NumberOfPIPPGRefs%2 != 0:&nbsp;&nbsp;// IS ODD NUMBERED </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>



</tbody>
</table>

## Description of fields

### StreamCodingType

It can have the following values:

 *	<b>0x01</b>: MPEG-1 video stream,
 *	<b>0x02</b>: MPEG-2 video stream,
 *	<b>0x1B</b>: MPEG-4 AVC video stream,
 *	<b>0x20</b>: MPEG-4 MVC video stream,
 *	<b>0xEA</b>: SMTPE VC-1 video stream,
 *	<b>0x24</b>: HEVC video stream (including DV stream),
 *	<b>0x03</b>: MPEG-1 audio stream,
 *	<b>0x04</b>: MPEG-2 audio stream,
 *	<b>0x80</b>: LPCM audio stream <i>(primary audio)</i>,
 *	<b>0x81</b>: Dolby Digital audio stream <i>(primary audio)</i>,
 *	<b>0x82</b>: DTS audio stream <i>(primary audio)</i>,
 *	<b>0x83</b>: Dolby Digital TrueHD audio stream <i>(primary audio)</i>,
 *	<b>0x84</b>: Dolby Digital Plus audio stream <i>(primary audio)</i>,
 *	<b>0x85</b>: DTS-HD High Resolution Audio audio stream <i>(primary audio)</i>,
 *	<b>0x86</b>: DTS-HD Master Audio audio stream <i>(primary audio)</i>,
 *	<b>0xA1</b>: Dolby Digital Plus audio stream <i>(secondary audio)</i>,
 *	<b>0xA2</b>: DTS-HD audio stream <i>(secondary audio)</i>,
 *	<b>0x90</b>: Presentation Graphics stream,
 *	<b>0x91</b>: Interactive Graphics stream,
 *	<b>0x92</b>: Text Subtitle stream.

### VideoFormat

It can have the following values:

 *	<b>1</b>: 480i,
 *	<b>2</b>: 576i,
 *	<b>3</b>: 480p,
 *	<b>4</b>: 1080i,
 *	<b>5</b>: 720p,
 *	<b>6</b>: 1080p,
 *	<b>7</b>: 576p,
 *	<b>8</b>: 2160p.

### FrameRate

It can have the following values:

 *	<b>1</b>: 24000/1001 FPS,
 *	<b>2</b>: 24 FPS,
 *	<b>3</b>: 25 FPS,
 *	<b>4</b>: 30000/1001 FPS,
 *	<b>6</b>: 50 FPS,
 *	<b>7</b>: 60000/1001 FPS.

### DynamicRangeType

It can have the following values:

 *	<b>0</b>: SDR,
 *	<b>1</b>: HDR10,
 *	<b>2</b>: Dolby Vision.

### ColorSpace

It can have the following values:

 *	<b>0</b>: Reserved,
 *	<b>1</b>: ITU-R Recommendation BT.709,
 *	<b>2</b>: ITU-R Recommendation BT.2020.

### AudioFormat

It can have the following values:

 *	<b>0x01</b>: mono,
 *	<b>0x03</b>: stereo,
 *	<b>0x06</b>: multichannel,
 *	<b>0x0C</b>: stereo and multichannel.

### SampleRate

It can have the following values:

 *	<b>0x01</b>: 48 KHz,
 *	<b>0x04</b>: 96 KHz,
 *	<b>0x05</b>: 192 KHz,
 *	<b>0x0C</b>: 48 & 192 KHz,
 *	<b>0x0E</b>: 48 & 96 KHz.

### CharacterCode

It can have the following values:

 *	<b>0x01</b>: UTF-8,
 *	<b>0x02</b>: UTF-16BE,
 *	<b>0x03</b>: Shift-JIS,
 *	<b>0x04</b>: KSC 5601-1987 including KSC 5653 <i>(also called EUC KR)</i>,
 *	<b>0x05</b>: GB18030-2000,
 *	<b>0x06</b>: GB2312,
 *	<b>0x07</b>: BIG5.

&nbsp;

