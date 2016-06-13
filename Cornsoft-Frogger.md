FROG.CAS
http://www.classiccmp.org/cpmarchives/trs80/Software/Model%201/F/Frogger%20(1983)(Sega)%5bCAS%5d.zip

First 6 blocks are standard system file format fare:

* $3C00 Length: 256
* $3D00 Length: 256
* $3E00 Length: 256
* $3F00 Length: 256
  * Loads the splash screen
* $7F9C Length: 100
  * Loads the loader
* $41E2 Length: 3
  * This puts the exec address of the loader in $41e2, which is auto-run upon return to the system command handler

The remainder of the file is a series of consecutive blocks of $3e bytes, so sized because timing. The splash screen features a 'time remaining' countdown which is updated after every block loads.

Each block has a checksum, but no other header information.

File loads to $4300, approx $3360 bytes in length

Loader:

```
7F9C: AF            xor  a          ; set cassette to unit 0 and enable it
7F9D: CD 12 02      call $0212      ;

7FA0: CD 96 02      call $0296      ; find header on tape, sync byte a5

7FA3: 21 00 43      ld   hl,$4300   ; main load address
7FA6: 16 D4         ld   d,$D4      ; number of blocks

; main loop

7FA8: 01 00 3E      ld   bc,$3E00   ; b = size of block in bytes, c = checksum initialised to 0

; inner (block) loop

7FAB: CD 35 02      call $0235      ; get byte from tape and store in memory
7FAE: 77            ld   (hl),a

7FAF: 81            add  a,c        ; update checksum
7FB0: 4F            ld   c,a

7FB1: 23            inc  hl         ; loop for all 3e bytes
7FB2: 10 F7         djnz $7FAB

7FB4: CD 35 02      call $0235      ; get checksum from file and verify it
7FB7: B9            cp   c
7FB8: 20 28         jr   nz,$7FE2

; update the remaining time counter.

7FBA: 3A AD 3F      ld   a,($3FAD)  ; seconds/unit digit
7FBD: 3D            dec  a
7FBE: FE 2F         cp   '0'-1
7FC0: 20 1B         jr   nz,$7FDD

7FC2: 3E 39         ld   a,'9'
7FC4: 32 AD 3F      ld   ($3FAD),a
7FC7: 3A AC 3F      ld   a,($3FAC)  ; seconds/tens digit
7FCA: 3D            dec  a
7FCB: FE 2F         cp   '0'-1
7FCD: 20 1A         jr   nz,$7FE9

7FCF: 3E 35         ld   a,'5'
7FD1: 32 AC 3F      ld   ($3FAC),a
7FD4: 3A AA 3F      ld   a,($3FAA)  ; minutes digit
7FD7: 3D            dec  a
7FD8: 32 AA 3F      ld   ($3FAA),a
7FDB: 18 0F         jr   $7FEC

7FDD: 32 AD 3F      ld   ($3FAD),a  ; update seconds/unit digit
7FE0: 18 0A         jr   $7FEC

7FE2: 3E 43         ld   a,$43      ; display error 'C' and loop until machine is reset
7FE4: 32 3E 3C      ld   ($3C3E),a
7FE7: 18 FE         jr   $7FE7

7FE9: 32 AC 3F      ld   ($3FAC),a  ; update seconds/tens digit

7FEC: 15            dec  d 
7FED: 20 B9         jr   nz,$7FA8   ; loop until all blocks loaded

7FEF: CD F8 01      call $01F8      ; turn off tape

7FF2: 21 A7 7E      ld   hl,$7EA7   ; vestigial copy protection?
7FF5: 11 A7 7F      ld   de,$7FA7
7FF8: 01 65 3A      ld   bc,$3A65
7FFB: 00            nop
7FFC: 00            nop

7FFD: C3 63 47      jp   $4763      ; enter game
```