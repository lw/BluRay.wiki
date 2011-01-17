## Movie PlayList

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
<tr><td colspan="2"><i> Starting at byte zero<i></td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator </td></tr>
<tr><td> 8 * 4 </td><td> TypeIndicator2 <i>(also called VersionNumber)</i> </td></tr>
<tr><td> 32 </td><td> PlayListStartAddress </td></tr>
<tr><td> 32 </td><td> PlayListMarkStartAddress </td></tr>
<tr><td> 32 </td><td> ExtensionDataStartAddress <i>(may be zero)</i> </td></tr>
<tr><td> 160 </td><td> <i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>AppInfoPlayList</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte PlayListStartAddress<i></td></tr>
<tr><td> - </td><td> <b><i>PlayList</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte PlayListMarkStartAddress<i></td></tr>
<tr><td> - </td><td> <b><i>PlayListMark</i></b> </td></tr>

<tr><td colspan="2"><i> Starting at byte ExtensionDataStartAddress<i></td></tr>
<tr><td> </td><td>if ExtensionDataAddress != 0: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>ExtensionData</i></b> </td></tr>
</tbody>
</table>

## AppInfoPlayList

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
<tr><td> </td><td>if PlaybackType == 2 || PlaybackType == 3: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;PlaybackCount </td></tr>
<tr><td> </td><td>else:
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> 64 </td><td> <b><i>UOMaskTable</i></b> </td></tr>
<tr><td> 1 </td><td> RandomAccessFlag </td></tr>
<tr><td> 1 </td><td> AudioMixFlag </td></tr>
<tr><td> 1 </td><td> LosslessBypassFlag </td></tr>
<tr><td> 13 </td><td> <i>reserved</i> </td></tr>
</tbody>
</table>

## PlayList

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
<tr><td> 16 </td><td> <i>reserved</i> </td></tr>
<tr><td> 16 </td><td> NumberOfPlayItems </td></tr>
<tr><td> 16 </td><td> NumberOfSubPaths </td></tr>
<tr><td> </td><td>for 1..NumberOfPlayItems: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>PlayItem</i></b> </td></tr>
<tr><td> </td><td>for 1..NumberOfSubPaths: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>SubPath</i></b> </td></tr>
</tbody>
</table>

## PlayItem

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
<tr><td> 8 * 5 </td><td> ClipInformationFileName </td></tr>
<tr><td> 8 * 4 </td><td> ClipCodecIdentifier </td></tr>
<tr><td> 12 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> ConnectionCondition </td></tr>
<tr><td> 8 </td><td> RefToSTCID </td></tr>
<tr><td> 32 </td><td> INTime </td></tr>
<tr><td> 32 </td><td> OUTTime </td></tr>
<tr><td> - </td><td> <b><i>UOMaskTable</i></b> </td></tr>
<tr><td> 1 </td><td> PlayItemRandomAccessFlag </td></tr>
<tr><td> 7 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> StillMode </td></tr>
<tr><td> </td><td>if StillMode == 1: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;StillTime </td></tr>
<tr><td> </td><td>else: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> - </td><td> <b><i>STNTable</i></b> </td></tr>
</tbody>
</table>

RefToSTCID: Reference to System Time Clock IDentifier.

## STNTable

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
<tr><td> 8 </td><td> NumberOfSecondaryPGStreamEntries </td></tr>
<tr><td> 40 </td><td> <i>reserved</i> </td></tr>
<tr><td> </td><td>for 1..NumberOfPrimaryVideoStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamEntry</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamAttributes</i></b> </td></tr>
<tr><td> </td><td>for 1..NumberOfPrimaryAudioStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamEntry</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamAttributes</i></b> </td></tr>
<tr><td> </td><td>for 1..NumberOfPrimaryPGStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamEntry</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamAttributes</i></b> </td></tr>
<tr><td> </td><td>for 1..NumberOfSecondaryPGStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamEntry</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamAttributes</i></b> </td></tr>
<tr><td> </td><td>for 1..NumberOfPrimaryIGStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamEntry</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamAttributes</i></b> </td></tr>
<tr><td> </td><td>for 1..NumberOfSecondaryAudioStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamEntry</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamAttributes</i></b> </td></tr>
<tr><td> </td><td>for 1..NumberOfSecondaryVideoStreamEntries: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamEntry</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>StreamAttributes</i></b> </td></tr>
</tbody>
</table>

## StreamEntry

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
<tr><td> 8 </td><td> StreamType </td></tr>
<tr><td> </td><td>if StreamType == 1: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToStreamPID </td></tr>
<tr><td> </td><td>if StreamType == 2: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToSubPathID </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToSubClipID </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToStreamPID </td></tr>
<tr><td> </td><td>if StreamType == 3: </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToStreamPID </td></tr>
<tr><td> </td><td>if StreamType == 4: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToSubPathID </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToSubClipID </td></tr>
<tr><td> 16 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;RefToStreamPID </td></tr>
<tr><td> - </td><td> <i>reserved</i> </td></tr>
</tbody>
</table>

Meaning of StreamType:

* Type 1: a stream of the clip used by the PlayItem recorded in disc,
* Type 2: a stream of the clip used by a SubPath recorded in disc,
* Type 3: a stream of the clip used by the PlayItem stored in local storage,
* Type 4: a stream of the clip used by a SubPath stored in local storage.

## StreamAttributes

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

## SubPath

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
<tr><td> 1 </td><td> isRepeatSubPath </td></tr>
<tr><td> 8 </td><td> NumberOfSubPlayItems </td></tr>
<tr><td> </td><td>for 1..NumberOfSubPlayItems: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>SubPlayItem</i></b> </td></tr>
</tbody>
</table>

## SubPlayItem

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
<tr><td> 8 * 5 </td><td> ClipInformationFileName </td></tr>
<tr><td> 8 * 4 </td><td> ClipCodecIdentifier </td></tr>
<tr><td> 27 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> ConnectionCondition </td></tr>
<tr><td> 1 </td><td> isMultiClipEntries </td></tr>
<tr><td> 8 </td><td> RefToSTCID </td></tr>
<tr><td> 32 </td><td> INTime </td></tr>
<tr><td> 32 </td><td> OUTTime </td></tr>
<tr><td> 16 </td><td> SyncPlayItemID </td></tr>
<tr><td> 32 </td><td> SyncStartPTS </td></tr>
<tr><td> </td><td>if isMultiClipEntries == 1: </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;NumberOfMultiClipEntries </td></tr>
<tr><td> 8 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<i>reserved</i> </td></tr>
<tr><td> </td><td> &nbsp;&nbsp;&nbsp;&nbsp;for 1..NumberOfSubPlayItems: </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b><i>ClipInformationFileName</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b><i>ClipCodecIdentifier</i></b> </td></tr>
<tr><td> - </td><td> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b><i>RefToSTCID</i></b> </td></tr>
</tbody>
</table>

## PlayListMark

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
<tr><td> 16 </td><td> NumberOfPlayListMarks </td></tr>
<tr><td> </td><td> for 1..NumberOfPlayListMarks: </td></tr>
<tr><td> 112 </td><td> &nbsp;&nbsp;&nbsp;&nbsp;<b><i>Mark</i></b> </td></tr>
</tbody>
</table>

## PlayListMark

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
<tr><td> 8 </td><td> <i>reserved</i> </td></tr>
<tr><td> 8 </td><td> MarkType </td></tr>
<tr><td> 16 </td><td> RefToPlayItemID </td></tr>
<tr><td> 32 </td><td> MarkTimeStamp </td></tr>
<tr><td> 16 </td><td> EntryESPID </td></tr>
<tr><td> 32 </td><td> Duration </td></tr>
</tbody>
</table>

