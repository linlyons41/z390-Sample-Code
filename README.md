# Tips from an OLD assembler programmer, who started with punch cards on a 1401

These days, I code, test, and run, mostly 360-compatible code, on the z390  (https://z390.org)  emulator. (I also use the SPFlite (https://spflite.com) editor, which looks like good old ISPF on real systems.) This is code I wrote, often use, and like.

There are two files. Each one is a complete program start, with all the macros and the ERR routine right in the source, because I like to keep the stuff I use visible where I'm using it.

- **START12.MLC**: R12 and R11 as bases, R13 pointing to a GETMAIN
- **START13.MLC**: R13 as both base and savearea

Change `ASDF` to your program name. I use ASDF for the program name, and change it when I use it.

Lines marked `CHECK ME` were filled in so each file assembles on its own (OPEN, CLOSE, the exit, and so on). Everybody does those their own way, so change them to suit.

## 4K boundaries, and the @@ code

I like programs on 4K boundaries. When they go into production, you can take that out (although it doesn't cost much), but it more than pays me in time while I'm testing. When the program starts on a 4K boundary, the last three hex digits of an address in a dump are the offset in the listing. No subtracting.

The @@ code at the end rounds my program up to a 4K boundary. (Sometimes it goes over 4K, and then it's 8K.) Keep it last.

```
         LTORG
@@PAD#0  EQU   *-ASDF+4095
@@PAD#1  EQU   @@PAD#0/(4096)
@@PAD#2  EQU   (@@PAD#1*4096)
         ORG   ASDF+@@PAD#2
```

## START12: when I'm going to do a GETMAIN

If I'm going to do a GETMAIN for tables, work areas, etc., then I use START12. It saves the caller's registers, does the GETMAIN, loads the GETMAIN address into R13, then I do the savearea chain, and the savearea is the start of the GETMAIN.

My personal preference is to also have the GETMAIN on a 4K boundary. On z390, if my program is loaded high, then a GETMAIN length of 4K-44 leaves space for the z390 memory control block and puts the GETMAIN on a 4K boundary. (That's a z390 thing. Don't expect it on a real system.)

I can use byte #1 of the PARM field to specify how many 4K blocks I want, because that's easy to do, and I don't need to have saved the PARM field already. It's one digit, 1 through 9 (4K to 36K). With no PARM, the default is 1.

Then I use the CLEAR macro to zero it all out, OR set the first section to blanks and zero out the rest.

## START13: R13 as base AND savearea

START13 is the other way I start. Yes, I cheat and use R13 for both base and savearea. (I also cheat and use 64 bytes as work area when appropriate. The only word that has to be saved is the caller's savearea address.) As above, I like the program to be on a 4K boundary.

Yes, that's not what they taught me, but with 50 years' experience, I've learned to cheat, and having an extra register is always a good thing. It's not reentrant.

## Registers

The TRT instruction changes R1 and R2, and I learned the hard way that R2 is a bad choice for a base register.

My general plan:

- High registers for base.
- The BAL return register is always the same one. I use R9, but anything would work.
- DSECT addresses go in registers below the BAL return register, then general stuff.
- I use 14, 15, 0, and 1 whenever I can, knowing that system functions wipe 'em out.

Q: But what if I want to do a BAL inside another subroutine?
A: EITHER I save R9 and load it at the end, or use R14 (in which case I have to keep track of stuff). OR, for a routine that gets called from all over, like PUTLINE, I use a different register (R10), so it never steps on R9. Yes, I get confused, but I've been bit using R9.

I only get to choose how I want to mess things up -- not whether.

## The macros

$$LA and REVB are only used as internal macros, within other macros. Actually, I like writing macros. Sometimes they even work.

**$$LA**: LA that also takes a register. `(R4)` becomes `0(R4)`, so the other macros can be handed either a field or a register.

**REVB**: reverse branch. `REVB BE,X` generates `BNE X`, `REVB BNH,X` generates `BH X`, and `REVB B,X` generates `NOP X`. It expects a B-type mnemonic (B, BE, BNE, BH, BNL, ...).

**ERR**: one line does the test, the branch around, the error number, and the message.

```
         ERR   BNE,'BAD PARM'      SHOW LOCATION, MSG, CARD, AND ABEND
         ERR   BNE,' JUST A NOTE'  FIRST CHAR BLANK = MSG AND RETURN
         ERR   B,'='               "=" NOT FOUND ERROR MSG
```

Error numbers are assigned automatically, so ERR 005 stays 005 when addresses shift. The message always includes the input card (in hex if it starts with something unprintable). I used to have an option for that, but I kept forgetting to code it, and I always wanted it.

The message-and-return trick is slick. To not abend, ERR backs up to the conditional branch around the call and EXecutes it as an unconditional branch (`LA R15,240`, then EX). The NOP from REVB is there only because it allows me to do this.

No doubled quotes inside ERR messages. They throw off the length.

**CLEAR**: fill an area with a character or hex byte, using MVCL.

```
         CLEAR 8(13),CARDEND,C=' '   FIRST PART OF GETMAIN IS PRINT
         CLEAR CARDEND,(R4),X='00'   ZERO ALL THE REST OF THE GETMAIN
```

The second operand is the address just PAST the end, not the last byte. If the operands are zero-length or reversed, CLEAR abends with a 0C3 instead of wiping out 16 meg of storage.

About that 0C3: CLEAR uses `EX 0,*` (EXecuting an EX) to abend. Some decades ago, a programmer told me, "you can't use EX 0,* because that's an IBM abend." The trouble with the ABEND macro is that it wipes out R1. EX 0,* doesn't touch any registers, so the dump shows exactly what they were. In CLEAR, R1 is the length, so R1=FFFFFFFF in the dump tells you TO equaled FROM.

**SAY**: for when you're processing a long file, and record #### causes a problem.

Put `SAY` several places in record processing. In a 'normal' run, SAY# just counts down from 0, and when the program abends, it might be 0000001534D in the dump. So you've gone through the SAY macro 1534 times and then abended.

For the NEXT run, you can code SAY=1534 in the PARM, and the program will stop with an S0C3 (EX 0,* again), at which point you can look around and set break points. Or code a smaller number, like 1533 or 1532, to stop earlier and watch what's going on before the abend actually happens.

I think I only used it for real once, but it was the only way to get to the code causing the error.

## z390 notes

- In z390, everything is `RECFM=FT`. That's the way files are stored, and z390 doesn't handle transitions very well. Sometimes very poorly, in fact.
- LINE-1 is just a blank on z390, but it's there as ASA carriage control in case this ever goes back to the real thing.
- Keep X'0D' and X'0A' out of print lines. That's z390's end-of-record marker in an FT file, and one in the middle of your data breaks the line in two. It shows up when you list saved tables, so translate unprintables to "." first.
- I always use EODAD=ZZ for SYSIN, and EODAD=Z for the main-line file. They're short, so the DCB fits before column 72. (Moving DCB over a column helps too.)
- I put PRINT NOGEN around the DCBs, because I really don't need to see the DCB expansion. Ever.
- The first time z390 sees an OPEN, CLOSE, GET, or PUT, it generates its own IHADCB, so there's no DCBD. That's 3 pages of DCB labels, so I wrap the first one in PUSH PRINT / PRINT NOGEN / POP PRINT too. The labels are all still there, just not printed in the middle of the listing.

-Lin (with much help from Claude)
