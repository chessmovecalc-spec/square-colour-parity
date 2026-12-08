# How to tell a square's colour from its name: the parity trick

I built ChessMoveCalc, a set of free chess tools, and one of the most common beginner questions I see is "is e6 a light square or a dark one?" You can memorise the board, but there is a faster method that works for every square: a one-line parity rule. This article explains the rule, proves it on worked examples, and shows where it matters in real games.

## The rule

Turn the file letter into a number: a = 1, b = 2, c = 3, d = 4, e = 5, f = 6, g = 7, h = 8. Add the rank number. If the sum is even, the square is dark. If the sum is odd, the square is light.

The anchor for the rule is a1, the bottom-left corner from White's side, which is always dark. a1 is file 1 plus rank 1, a sum of 2, which is even, so dark. Moving one step in any direction (along a rank or a file) changes the sum by one, so the parity flips, which is exactly what a chequerboard does.

## Worked examples

| Square | File number | Rank | Sum | Colour |
|--------|-------------|------|-----|--------|
| a1 | 1 | 1 | 2 | dark |
| h1 | 8 | 1 | 9 | light |
| d4 | 4 | 4 | 8 | dark |
| e4 | 5 | 4 | 9 | light |
| f7 | 6 | 7 | 13 | light |
| c6 | 3 | 6 | 9 | light |
| g2 | 7 | 2 | 9 | light |
| b8 | 2 | 8 | 10 | dark |

Check h1 against the picture in your head: the white rook's corner on the kingside is a light square, so "light square on the right" for White is a good reminder (the saying is "white on the right"). The sum for h1 is 9, odd, light, which agrees.

A quick check on the bishops: White's c1 bishop is on file 3, rank 1, sum 4, even, dark. That is why it is called the dark-squared bishop. White's f1 bishop is on file 6, rank 1, sum 7, odd, light: the light-squared bishop. Black's bishops mirror this: the c8 bishop is file 3 plus rank 8, sum 11, odd, light; the f8 bishop is file 6 plus rank 8, sum 14, even, dark.

## A shortcut: same-colour test between two squares

You often need to know whether two squares share a colour, for example to decide if a bishop can ever reach a target. Two squares have the same colour exactly when the sum of their file difference and rank difference is even. A bishop on c1 and a target on h6: file difference 8 - 3 = 5, rank difference 6 - 1 = 5, total 10, even, so same colour. The bishop can reach h6 (and it can, along the diagonal c1 to h6, since the differences are equal). Compare c1 and h5: file difference 5, rank difference 4, total 9, odd, different colours, so a c1 bishop can never land on h5, however many moves it gets.

## Why this matters in play

**Wrong-colour bishop and rook pawn.** In a king, bishop and rook-pawn ending, the result depends on whether the bishop controls the pawn's promotion square. A white pawn on h-file promotes on h8, and h8 is file 8 plus rank 8, sum 16, even, dark. If the White bishop is light-squared, it cannot cover h8, and with the defending king in the corner the game is typically a draw. Using the rule you can check this in two seconds instead of drawing the board.

**Opposite-coloured bishops.** Endgames with bishops on opposite colours are famous for drawing even when one side is a pawn or two up. The test above tells you instantly whether the bishops are of the same or of opposite colours: compute the colour of each bishop's current square and compare.

**Knight moves flip colour.** A knight always moves from a light square to a dark square or the reverse. The rule shows why: a knight move changes the file by one and the rank by two (or file by two and rank by one), so the sum changes by an odd number (1 + 2 = 3 or 2 + 1 = 3, or by differences like 1 - 2 = -1), which flips parity. Check: Nf3 starts on g1 (7 + 1 = 8, dark) and lands on f3 (6 + 3 = 9, light). The colour flipped.

## Reading coordinates in notation

Algebraic notation names squares with the same file letter and rank number, so everything above applies directly to move text. In "Bxh7+" the target is file 8 and rank 7, sum 15, a light square, so the capturing bishop must be the light-squared one (the f1 bishop's descendant). It is a small piece of free information: the colour of the destination square tells you which bishop moved when the move text does not say.

## Practice drill

1. Pick ten random squares from a position in a game you have played.
2. Say "light" or "dark" using the parity rule before checking a board.
3. Time yourself. Most players reach under two seconds per square within a week.
4. Repeat with a diagonal: name every square on the long diagonal a1-h8 and confirm they are all dark. Sums are 2, 4, 6, 8, 10, 12, 14, 16, all even.

## Common mistakes

- Mixing up the corner. a1 is dark, not light. From White's side the lower-left corner is dark and the lower-right (h1) is light.
- Forgetting that the rule holds from either side of the board. The board is the same from Black's side; the squares have not changed colour, only the viewpoint.
- Using rank + file letter position inconsistently. Pick a = 1 and stick to it. If you used a = 0, a1 would have a sum of 1 and everything would invert.

## FAQ

**Is the rule exact for all 64 squares?** Yes. It follows directly from the alternating pattern of the board and the fact that a1 is dark.

**Does it work for chess variants?** For boards that alternate colours and start with a dark corner at a1, yes.

**Can I use it for blindfold chess?** It is one of the standard tricks, together with remembering that diagonals keep one colour.

## Takeaway

File number plus rank number: even is dark, odd is light. Two squares share a colour when the total of their file and rank differences is even. With that you can name square colours, identify which bishop moved, and judge wrong-colour-bishop endings quickly. If you want a deeper walk through how files and ranks are numbered and named, the [ChessMoveCalc coordinates guide](https://chessmovecalc.com/blog/chess-coordinates-explained/) covers the naming system and how to memorise it.
