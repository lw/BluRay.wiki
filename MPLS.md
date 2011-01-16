# MPLS

## MPLS_File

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
<tr><td><pre>  8 * 4 </pre></td><td> TypeIndicator </td></tr>
<tr><td><pre>  8 * 4 </pre></td><td> TypeIndicator2 <i>(also called VersionNumber)</i> </td></tr>
<tr><td><pre>  32 </pre></td><td> PlayListStartAddress </td></tr>
<tr><td><pre>  32 </pre></td><td> PlayListMarkStartAddress </td></tr>
<tr><td><pre>  32 </pre></td><td> ExtensionDataStartAddress <i>(may be zero)</i> </td></tr>
<tr><td><pre>  160 </pre></td><td> <i>reserved</i> </td></tr>
<tr><td><pre>  - </pre></td><td> <b><i>MPLS_AppInfo</i></b> </td></tr>

<tr><td colspan="2"> &nbsp; </td></tr>
<tr><td colspan="2"><i> Starting at byte PlayListStartAddress<i></td></tr>
<tr><td><pre>  - </pre></td><td> <b><i>MPLS_PlayList</i></b> </td></tr>

<tr><td colspan="2"> &nbsp; </td></tr>
<tr><td colspan="2"><i> Starting at byte PlayListMarkStartAddress<i></td></tr>
<tr><td><pre>  - </pre></td><td> <b><i>MPLS_PlayListMark</i></b> </td></tr>

<tr><td colspan="2"> &nbsp; </td></tr>
<tr><td colspan="2"><i> Starting at byte ExtensionDataStartAddress<i></td></tr>
<tr><td><pre>  - </pre></td><td> <b><i>MPLS_ExtensionData</i></b> </td></tr>
</tbody>
</table>
