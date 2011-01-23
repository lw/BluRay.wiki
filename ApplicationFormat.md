# Application Format for BD-ROM

The tree-like file structure inside a BD-ROM is organized in two main directories, placed directly in the root of the filesystem: <b>BDMV</b> and <b>CERTIFICATE</b>.

## BDMV

The BDMV directory contains everything related to the multimedial aspects of the disc. It has a base structure, which can be extended when optional features are in use (like BD-J and stereoscopy). This base structure is replicated inside the <b>BACKUP</b> directory, which resides in this directory too.

The base structure is formed by two files (<b>index.bdmv</b> and <b>MovieObject.bdmv</b>) and three directories (<b>PLAYLIST</b>, <b>CLIPINF</b> and <b>STREAM</b>).

### index.bdmv

The [[Index Table File|INDX]] contains a list of titles, entry-points for the BD-ROM. Each title contains a reference to a movie object, which has to be started when the title gets selected.

### MovieObject.bdmv

The [[MovieObject File|MOBJ]] contains a list of movie objects, sets of navigation commands that tell the player what to do in order to play the BD-ROM correctly. Such commands include, for example, the start of specific playlist.

### PLAYLIST

This directory contains [[Movie PlayList File|MPLS]]s, each named "xxxxx.MPLS" (where "xxxxx" is a 5-digit number). A playlist specifies an order in which clips (or parts of them) get played.

### CLIPINF

This directory contains [[Clip Information File|CLPI]]s, each names "xxxxx.CLPI" (where "xxxxx" is a 5-digit number). A clip information file contains informations about streams included in an associated MPEG-2 Transport Stream (named with the same number but with the "M2TS" extension) inside the STREAM directory.

### STREAM

This directory contains [[MPEG-2 Transport Stream|M2TS]]s, each named "xxxxx.M2TS" (where "xxxxx" is a 5-digit number). Each stream corresponds to a Clip Information File contained in the CLIPINF directory. This is the only base directory that isn't duplicated in the BACKUP directory, since it's the one with the largest content, organized in such way that a corruption doesn't affect the playing of the whole BD-ROM.

&nbsp;

