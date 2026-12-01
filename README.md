(*I don't think this counts as hours worked, but I spent 1 hour researching the idea and designing it as a drawing. If it doesn't count, just don't add this journal to the total time,  reviewer!*)

---

#  ***On/Offline Chess!***

So, what if you could play chess with people across the world (like on Chess.com), but on a physical chessboard?

The idea is to have a Raspberry Pi Zero inside the board, a display of some kind acting as the board itself (or placed on the side), and just **one set of physical chess pieces (white)**.

When you start, you place the pieces in the formation shown on the screen and press start.

---

## **But how will it track the pieces?**

I first thought of using a camera, but that wouldn't be very practical. NFC is another option, but it would be expensive to put a reader on every square.

**MAGNETS!**

Under each square, there would be a reed switch that detects magnets.

Each chess piece would have a small magnet inside it. When you pick up a piece, the magnet disconnects from the reed switch, allowing the Raspberry Pi to detect that the piece has been picked up.

When you place it on another square, the system detects its new position, checks whether the move is valid, and sends it to the server (a simple Linux server hosted on Altare or something similar).

On the other player's board, the move is then displayed on the screen!!!!

---

## **The display**

My original plan was to use a massive screen as the chessboard itself, but that could get expensive (unless I find a cheap screen that fits).

Another idea is to use a smaller display at the edge of the board, with LED lights to indicate the moves.

---


It's basically a physical controller for online chess!

It could be especially useful for people who are stuck at home all day, for example because of an illness, allowing them to play chess with friends, family, or other people around the world using a real chessboard.
