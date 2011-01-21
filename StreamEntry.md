# StreamEntry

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
</tbody>
</table>

Meaning of StreamType:

* Type 1: a stream of the clip used by the PlayItem recorded in disc,
* Type 2: a stream of the clip used by a SubPath recorded in disc,
* Type 3: a stream of the clip used by the PlayItem stored in local storage,
* Type 4: a stream of the clip used by a SubPath stored in local storage.

