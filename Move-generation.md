This page contains descriptions of the general logic behind finding possible moves for each piece.
# Prerequisites to follow along:
* Understanding Bit-shifting - https://www.interviewcake.com/concept/java/bit-shift
* Understanding bitwise operations

# Chess board representation recap - LINK TO BOARD REPRESENTATION
Our chess board is represented using 15 different bitboards. One for each piece white and black piece.
<font size="10" face="Courier New" > 
<table>
<tr>
<th>0-63 bit positons</th>
<th>White pawn bitboard</th>
<th>Black pawn bitboard</th>
</tr>
<tr>
<td style="text-align:center">

```
8  63 62 61 60 59 58 57 56
7  55 54 53 52 51 50 49 48
6  47 46 45 44 43 42 41 40
5  39 38 37 36 35 34 33 32
4  31 30 29 28 27 26 25 24
3  23 22 21 20 19 18 17 16
2  15 14 13 12 11 10 09 08
1  07 06 05 04 03 02 01 00
   A  B  C  D  E  D  G  H
```

</td>
<td style="text-align:center">

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  1  1  1  1  1  1  1  1
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
```

</td>
<td>

```
8  0  0  0  0  0  0  0  0
7  1  1  1  1  1  1  1  1
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
```
</td>
</tr>
</table>
</font>

# <i><a href="github.com">lookup-white-pawn-moves</a></i>

A white pawn has 4 possible moves that it can make initially:
        
           2
        3  1  4
           P
It can move 1 or 2 steps forward as well as an attack on the diagonal left or right. Moving forward requires there to be no opponent or own pieces in front of it. If the pawn has already moved once, it can no longer move two squares forward per move.
Attacking on the diagonal requires that an opponent piece is placed on that diagonal.

It can be summed up to these 4 moves:
* Single-push 
* Double-push
* Diagonal left attack
* Diagonal right attack


In the pawn-bitboard below, we want to simulate all its possible moves. We do so by setting the bit at every possible move position from the pawns current position.

<table style="width:100%">
<tr>
<th>White pawn bitboard (Current)</th>
</tr>
<tr>
<td style="text-align:center">

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  1  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
```

</td>
</tr>
</table>

## Finding Possible moves
Since there are 4 possible pawn moves these bits can basically be simulated with 4 bitshift operations.

### Single-push
To simulate the pawn moving one step forward, we can bitshift the pawn bitboard 8 to the left. (Pawn-bitboard << 8)
We also need to make sure there are currently no other pieces blocking this square. - (Pawn-bitboard << 8) & empty-squares

### Double-push


### Diagonal left attack

### Diagonal right attack
 2. Double-push - Bit-shifting the single-push bitboard by 8 to the left. ((Single-push & rank-3) << 8) & empty-squares
 3. Diagonal left attack - Bit-shifting the pawn bitboard by 9 to the left. 
 4. Diagonal right attack - Bit-shifting the pawn bitboard by 7 to the left.

For an overview of the number of shifts needed to move in a specific direction see INSERT DIRECTIONS DOCUMENTATION LINK

<table style="width:100%">
<tr>
<th>Pawn bitboard << 8 = <br>Single push</th>
<th>Single push bitboard << 8 = <br>Double push</th>
<th>Pawn bitboard << 9 =<br> Diagonal left attack</th>
<th>Pawn bitboard << 7 =<br>Diagonal right attac</th>
</tr>
<tr>
<td style="text-align:center">

<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  <b>1</b>  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
<td style="text-align:center">

<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  <b>1</b>  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
<td style="text-align:center">
<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  <b>1</b>  0  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>
</td>
<td style="text-align:center">
<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  <b>1</b>  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
</tr>
</table>

This leaves us with 4 bitboards representing each move. However, we can only make these moves if there are opponent pieces on the diagonal and no blocking pieces in front.

<table>
<tr>
<th>Diagonal left attack | <br>Diagonal right attack</th>
<th>Opponent pieces</th>
<th>Diagonal left attack | <br>Diagonal right attack & <br>Opponent pieces</th>
</tr>
<td style="text-align:center">
<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  <b>1</b>  0  <b>1</b>  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
</tr>
<td style="text-align:center">
<pre>
8  1  1  1  1  1  1  1  1
7  1  0  0  1  1  1  1  1
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  1  0  0  0  0  0  0
3  0  0  <strong>1</strong>  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
</tr>
<td style="text-align:center">
<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  <strong>1</strong>  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
</tr>
</table>
<table>
<tr>
<th>Single-push | <br>Double-push</th>
<th>Empty-slots</th>
<th>Single-push | <br>Double-push & <br>Empty slots</th>
</tr>
<td style="text-align:center">
<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  <b>1</b>  0  0  0  0  0  0
3  0  <b>1</b>  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
</tr>
<td style="text-align:center">
<pre>
8  0  0  0  0  0  0  0  0
7  0  1  1  0  0  0  0  0
6  1  1  1  1  1  1  1  1
5  1  1  1  1  1  1  1  1
4  1  0  1  1  1  1  1  1
3  1  1  1  1  1  1  1  1
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
</tr>
<td style="text-align:center">
<pre>
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  <strong>1</strong>  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
</pre>

</td>
</tr>
</table>

### Edge cases
* After pawn has moved, it can no longer move 2 spaces per move.
* Attacking diagonal left, when a pawn is on A
* Attacking diagonal right, when a pawn is on H


### En passant
TODO