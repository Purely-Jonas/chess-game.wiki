Prerequisites: Understand bitboard

The Hyperbola Quintessence is based on something called [o^(o-2r) trick or Subtracting a Rook from a Blocking Piece](https://www.chessprogramming.org/Subtracting_a_Rook_from_a_Blocking_Piece)

Good explanation - https://www.youtube.com/watch?v=bCH4YK6oq8M

# Rooks
The rook can move horizontal and vertical freely on the board until it captures an opponent piece or is blocked by the edge of the board or another of its own pieces. The challenge here is that unlike with the knight, we cannot just jump over pieces blocking our path. The rook cannot move further than the piece that has blocked its path. 
Looking at the bitboards below the possible moves of the White rook should look like this:
<table style="width:100%">
<tr>
<th>White rook bitboard</th>
<th>Black pawns bitboard<br>(blocking pieces)</th>
<th>Possible rook moves</th>
</tr>
<tr>
<td style="text-align:center">

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  1  0  0
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  0  0  0  0  0  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
```

</td>
<td style="text-align:center">

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  1  1  0  0  0  0  0  1
5  0  0  0  0  0  0  0  0
4  0  0  0  0  0  0  0  0
3  0  0  0  0  0  0  0  0
2  0  0  1  1  1  1  1  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
```

</td>
<td style="text-align:center">

```
8  0  0  0  0  0  1  0  0
7  0  0  0  0  0  1  0  0
6  0  1  1  1  1  1  1  1
5  0  0  0  0  0  1  0  0
4  0  0  0  0  0  1  0  0
3  0  0  0  0  0  1  0  0
2  0  0  0  0  0  1  0  0
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H
```

</td>
</tr>
</table>
The rook can move to capture the pawn on B6, but it cannot move to A6 because of the blocking piece on B6. It also cannot move to D1 due to the same reason. The d2 pawn is blocking its path.  

We need some way to calculate the moves up until a blocking piece and not any further. One way could be to look at every possible position to check if a piece is blocking the path of the rook, but this is very time consuming to look at individual spaces like that. It would be easier if we could use fast bit operations to calculate these positions quickly. 

There is a trick to do this called the Hyperbola Quintessence:

# The Hyperbola Quintessence
The Hyperbola Quintessence is based on something called [o^(o-2r) trick or Subtracting a Rook from a Blocking Piece](https://www.chessprogramming.org/Subtracting_a_Rook_from_a_Blocking_Piece)


