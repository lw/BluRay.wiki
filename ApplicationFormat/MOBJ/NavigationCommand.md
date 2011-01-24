# NavigationCommand

## Used in...

This object is used by [[MovieObjects|MovieObjects]], in the [[MovieObject File|MOBJ]].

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
<tr><td> 3 </td><td> OperandCount </td></tr>
<tr><td> 2 </td><td> CommandGroup </td></tr>
<tr><td> 3 </td><td> CommandSubGroup </td></tr>
<tr><td> 1 </td><td> ImmediateValueFlag for operand Destination </td></tr>
<tr><td> 1 </td><td> ImmediateValueFlag for operand Source </td></tr>
<tr><td> 2 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> BranchOption </td></tr>
<tr><td> 4 </td><td> <i>reserved</i> </td></tr>
<tr><td> 4 </td><td> CompareOption </td></tr>
<tr><td> 3 </td><td> <i>reserved</i> </td></tr>
<tr><td> 5 </td><td> SetOption </td></tr>
<tr><td> 32 </td><td> Destination </td></tr>
<tr><td> 32 </td><td> Source </td></tr>
</tbody>
</table>

## Description of fields

### OperandCount

This field specify how many operands have to be evaluated.
It can have three values: 0 (no operand evaluated), 1 (only Destination is evaluated) or 2 (both Destination and Source are evaluated).

### CommandGroup, CommandSubGroup, BranchOption, CompareOption and SetOption

These five fields identify the command that has to be performed.
Here are the possible values they can assume and the commands that corresponds to them:

<table width="100%">

<col width="16%" />
<col width="16%" />
<col width="16%" />
<col width="16%" />
<col width="16%" />
<col width="20%" />

<thead>
<tr>
<td><b> CommandGroup </b></td>
<td><b> CommandSubGroup </b></td>
<td><b> BranchOption </b></td>
<td><b> CompareOption </b></td>
<td><b> SetOption </b></td>
<td><b> Command </b></td>
</tr>
</thead>

<tbody>
<tr><td> 00 </td><td> 000 </td><td> 0000 </td><td> ---- </td><td> ----- </td><td> Branch_Nop </td></tr>
<tr><td> 00 </td><td> 000 </td><td> 0001 </td><td> ---- </td><td> ----- </td><td> Branch_GoTo </td></tr>
<tr><td> 00 </td><td> 000 </td><td> 0010 </td><td> ---- </td><td> ----- </td><td> Branch_Break </td></tr>
<tr><td> 00 </td><td> 001 </td><td> 0000 </td><td> ---- </td><td> ----- </td><td> Branch_JumpObject </td></tr>
<tr><td> 00 </td><td> 001 </td><td> 0001 </td><td> ---- </td><td> ----- </td><td> Branch_JumpTitle </td></tr>
<tr><td> 00 </td><td> 001 </td><td> 0010 </td><td> ---- </td><td> ----- </td><td> Branch_CallObject </td></tr>
<tr><td> 00 </td><td> 001 </td><td> 0011 </td><td> ---- </td><td> ----- </td><td> Branch_CallTitle </td></tr>
<tr><td> 00 </td><td> 001 </td><td> 0100 </td><td> ---- </td><td> ----- </td><td> Branch_Resume </td></tr>
<tr><td> 00 </td><td> 010 </td><td> 0000 </td><td> ---- </td><td> ----- </td><td> Branch_PlayList </td></tr>
<tr><td> 00 </td><td> 010 </td><td> 0001 </td><td> ---- </td><td> ----- </td><td> Branch_PlayItem </td></tr>
<tr><td> 00 </td><td> 010 </td><td> 0010 </td><td> ---- </td><td> ----- </td><td> Branch_PlayMark </td></tr>
<tr><td> 00 </td><td> 010 </td><td> 0011 </td><td> ---- </td><td> ----- </td><td> Branch_Terminate </td></tr>
<tr><td> 00 </td><td> 010 </td><td> 0100 </td><td> ---- </td><td> ----- </td><td> Branch_LinkItem </td></tr>
<tr><td> 00 </td><td> 010 </td><td> 0101 </td><td> ---- </td><td> ----- </td><td> Branch_LinkMark </td></tr>
<tr><td> 01 </td><td> --- </td><td> ---- </td><td> 0001 </td><td> ----- </td><td> Compare_BC </td></tr>
<tr><td> 01 </td><td> --- </td><td> ---- </td><td> 0010 </td><td> ----- </td><td> Compare_EQ </td></tr>
<tr><td> 01 </td><td> --- </td><td> ---- </td><td> 0011 </td><td> ----- </td><td> Compare_NE </td></tr>
<tr><td> 01 </td><td> --- </td><td> ---- </td><td> 0100 </td><td> ----- </td><td> Compare_GE </td></tr>
<tr><td> 01 </td><td> --- </td><td> ---- </td><td> 0101 </td><td> ----- </td><td> Compare_GT </td></tr>
<tr><td> 01 </td><td> --- </td><td> ---- </td><td> 0110 </td><td> ----- </td><td> Compare_LE </td></tr>
<tr><td> 01 </td><td> --- </td><td> ---- </td><td> 0111 </td><td> ----- </td><td> Compare_LT </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 00001 </td><td> Set_Move </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 00010 </td><td> Set_Swap </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 00011 </td><td> Set_Add </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 00100 </td><td> Set_Sub </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 00101 </td><td> Set_Mul </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 00110 </td><td> Set_Div </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 00111 </td><td> Set_Mod </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01000 </td><td> Set_Rnd </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01001 </td><td> Set_And </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01010 </td><td> Set_Or </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01011 </td><td> Set_Xor </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01100 </td><td> Set_Bitset </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01101 </td><td> Set_Bitclr </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01110 </td><td> Set_ShiftLeft </td></tr>
<tr><td> 11 </td><td> 000 </td><td> ---- </td><td> ---- </td><td> 01111 </td><td> Set_ShiftRight </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 00001 </td><td> Set_SetStream </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 00010 </td><td> Set_SetNVTimer </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 00011 </td><td> Set_ButtonPage </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 00100 </td><td> Set_EnableButton </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 00101 </td><td> Set_DisableButton </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 00110 </td><td> Set_SetSecondaryStream </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 00111 </td><td> Set_PopupOff </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 01000 </td><td> Set_StillOn </td></tr>
<tr><td> 11 </td><td> 001 </td><td> ---- </td><td> ---- </td><td> 01001 </td><td> Set_StillOff </td></tr>
</tbody>
</table>

### ImmediateValueFlag

The immediate value of an operand is its 32-bit value as it is.
The elaborated value of an operand is the value that is passed to the command.

Normally the evaluated value of an operand is the value of the register having as index its immediate value.
But, if the corresponding ImmediateValueFlag is active, the evaluated value is the immediate value itself.

So, one can resume it as: if its ImmediateValueFlag is active, the operand is passed as a value, otherwise it's passed as a pointer.

### Destination

The first operand. Its use varies on command-basis.

### Source

The second operand. Its use varies on command-basis.

&nbsp;

