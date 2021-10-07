This page contains descriptions of the general logic behind finding possible moves for each piece.
## Prerequisites to follow along:
* Understanding Bit-shifting - https://www.interviewcake.com/concept/java/bit-shift
* Understanding bitwise operations


# Chess board representation recap - LINK TO BOARD REPRESENTATION
Our chess board is represented using 15 different bitboards. One for each piece white and black piece. 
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
<pre>
         <b>0-63 bits                 White pawn bitboard<b>          Black pawn bitboard</b>
8  63 62 61 60 59 58 57 56    8  0  0  0  0  0  0  0  0    8  0  0  0  0  0  0  0  0
7  55 54 53 52 51 50 49 48    7  0  0  0  0  0  0  0  0    7  1  1  1  1  1  1  1  1
6  47 46 45 44 43 42 41 40    6  0  0  0  0  0  0  0  0    6  0  0  0  0  0  0  0  0
5  39 38 37 36 35 34 33 32    5  0  0  0  0  0  0  0  0    5  0  0  0  0  0  0  0  0
4  31 30 29 28 27 26 25 24    4  0  0  0  0  0  0  0  0    4  0  0  0  0  0  0  0  0
3  23 22 21 20 19 18 17 16    3  0  0  0  0  0  0  0  0    3  0  0  0  0  0  0  0  0
2  15 14 13 12 11 10 09 08    2  1  1  1  1  1  1  1  1    2  0  0  0  0  0  0  0  0
1  07 06 05 04 03 02 01 00    1  0  0  0  0  0  0  0  0    1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H        A  B  C  D  E  D  G  H       A  B  C  D  E  D  G  H
</pre>

# <i><a href="github.com">lookup-white-pawn-moves</a></i>

A white pawn has 4 possible moves that it can moves it can make initially:
        
           2
        3  1  4
           P
It can move 1 or 2 steps forward as well as an attack on the diagonal left or right. Moving forward requires there to be no opponent or own pieces in front of it. If the pawn has already moved once, it can no longer move two squares forward per move.
Attacking on the diagonal requires that an opponent piece is placed on that diagonal.

In the pawn-bitboard below, we want to simulate all its possible moves. We do so by setting the bit at every position it can move to from its current position.

<table>
<tr>
<th>White pawn bitboard (Current)</th>
<th>Possible moves (Target)</th>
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
<td style="text-align:center">

```
8  0  0  0  0  0  0  0  0
7  0  0  0  0  0  0  0  0
6  0  0  0  0  0  0  0  0
5  0  0  0  0  0  0  0  0
4  0  1  0  0  0  0  0  0
3  1  1  1  0  0  0  0  0 
2  0  0  0  0  0  0  0  0  
1  0  0  0  0  0  0  0  0
   A  B  C  D  E  D  G  H 
```

</td>
</tr>
</table>
We already know 



### Directions
```
northwest    north   northeast           
        +9    +8    +7
            \  |  /
west     1 <-  0 -> -1    east
            /  |  \
        -7    -8    -9
southwest    south   southeast
```





### Steps to calculate pawn moves
* Single-push 
* Double-push
* Diagonal left attack
* Diagonal right attack




### Directions
```
northwest    north   northeast           
        +9    +8    +7
            \  |  /
west     1 <-  0 -> -1    east
            /  |  \
        -7    -8    -9
southwest    south   southeast
```

