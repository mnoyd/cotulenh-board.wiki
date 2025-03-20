  background-position: center;
  background-repeat: no-repeat;
  display: block; /* Override flex display */
  /*display: block; /* Override flex display */
}

      const board = CommanderChessBoard(document.getElementById('board-1'), {
        // fen: '1n8g/11/5s5/11/11/5g5/11/11/5F5/11/2N8/11',
        fen: '3c7/11/11/11/11/11/11/11/11/1N8/2T3M4/11',
        fen: '3c7/11/11/11/11/11/11/5(+T+M)5/11/1N9/11/11',
        drawable: {
          enabled: true, // Enable drawing
          defaultSnapTo: false, // Disable snapping to squares by default

  if (piece.carrying) {
    const baseStep = 50;
    const offsetStepX = 0.1 * baseStep;
    const offsetStepY = -0.2 * baseStep;
    const baseStep = 35;
    const offsetStepX = 0.2 * baseStep;
    const offsetStepY = -0.1 * baseStep;
    let zIndex = parseInt(basePieceNode.style.zIndex, 10) + 1;

    for (let i = 0; i < piece.carrying.length; i++) {
# Forsyth-Edwards Notation (FEN) for Commander Chess

**What is FEN?**

Forsyth-Edwards Notation (FEN) is a standard notation for describing a particular board position of a chess game. In the context of Commander Chess, FEN is adapted to represent the unique pieces and rules of this variant. It's a single-line string that contains all the essential information needed to reconstruct the game's state.

**Purpose in Commander Chess**

FEN in Commander Chess serves the same primary purposes as in standard chess:

*   **Saving and Restoring Game Positions:**  FEN allows you to easily save a game at any point and resume it later or on a different platform.
*   **Sharing Game Positions:** You can share specific board setups with others for analysis, puzzles, or to start a game from a non-standard position.
*   **Game Databases and Analysis:** FEN is used in software and databases to store and analyze Commander Chess games.

**Commander Chess FEN Structure**

Commander Chess FEN is based on ranks (rows) and piece placement. It describes the board from rank 11 down to rank 0.

The FEN string is composed of the following components, separated by spaces (although in the current implementation, only the piece placement part is primarily used):

1.  **Piece Placement:**  Describes the piece configuration on the board.
2.  *Other fields (if needed in the future)*: Standard FEN for chess includes fields for side to move, castling rights, en passant target square, halfmove clock, and fullmove number.  Currently, Commander Chess FEN as implemented in the provided code focuses solely on piece placement.

**Piece Placement Details**

The piece placement is described rank by rank, starting from rank 11 and going down to rank 0, with ranks separated by forward slashes `/`.

For each rank, the content describes the pieces and empty squares from file 'a' to 'l'.

*   **Piece Representation:** Each piece is represented by a single letter.
    *   **Color:** Lowercase letters represent **blue** pieces, and uppercase letters represent **red** pieces.
    *   **Role:** The letter indicates the piece type:
        *   `c` / `C`: Commander
        *   `i` / `I`: Infantry
        *   `t` / `T`: Tank
        *   `m` / `M`: Militia
        *   `e` / `E`: Engineer
        *   `a` / `A`: Artillery
        *   `g` / `G`: Anti-Air
        *   `s` / `S`: Missile
        *   `f` / `F`: Air Force
        *   `n` / `N`: Navy
        *   `h` / `H`: Headquarter
    *   **Promotion:** A `+` symbol **precedes** the piece letter to indicate a promoted piece (e.g., `+t` for a promoted blue tank). Note: Commanders cannot be promoted.

*   **Empty Squares:** Consecutive empty squares are denoted by digits `1` through `9`. For example, `3` means three empty squares in a row.

*   **Carried Pieces:**  If a piece is carrying other pieces (a unique feature of Commander Chess), this is represented using parentheses. The carrier piece is listed first, followed by the carried pieces, all enclosed in parentheses. For example, `(nif)` represents a blue navy carrying a blue infantry and a blue air force. Promotion can also be indicated for pieces within the carried piece notation, like `(+ti)`.

**Example FEN Strings**

*   **Starting Position:**
    `6c4/1n2fh1hf2/3a2s2a1/2n1gt1tg2/2i3m3i/11/11/2I3M3I/2N1GT1TG2/3A2S2A1/1N2FH1HF2/6C4`

*   **A board with a promoted red Infantry:**
    `11/11/11/11/11/11/11/11/11/11/10+I/11`

*   **A red Tank carrying a blue Militia:**
    `11/11/11/11/11/11/11/11/11/11/10(Tm)/11`

*   **A Navy carrying a Tank and an Infantry:**
    `11/11/11/11/11/11/11/11/11/11/10(nti)/11`

*   **An Air Force carrying a Tank and a Militia:**
    `11/11/11/11/11/11/11/11/11/11/10(fti)/11`

**Carrier Types and Capabilities**

Certain pieces in Commander Chess have the ability to carry other pieces. This is denoted in FEN using the parenthesis notation described above. Here's a breakdown of which pieces can carry others and what they can carry:

*   **Navy (n/N):**
    *   **Maximum Capacity:** 2 carried pieces.
    *   **Slot 1:** Can carry a **Tank (t/T)** or **Air Force (f/F)**.
    *   **Slot 2:** Can carry a **Commander (c/C)**, **Infantry (i/I)**, **Militia (m/M)**, or **Tank (t/T)**.
    *   **Example FEN:** `(nti)` - Navy carrying a Tank and an Infantry.

*   **Tank (t/T):**
    *   **Maximum Capacity:** 1 carried piece.
    *   **Slot 1:** Can carry a **Commander (c/C)**, **Infantry (i/I)**, or **Militia (m/M)**.
    *   **Example FEN:** `(tm)` - Tank carrying a Militia.

*   **Engineer (e/E):**
    *   **Maximum Capacity:** 1 carried piece.
    *   **Slot 1:** Can carry **Artillery (a/A)**, **Anti-Air (g/G)**, or **Missile (s/S)**.
    *   **Example FEN:** `(eg)` - Engineer carrying Anti-Air.

*   **Air Force (f/F):**
    *   **Maximum Capacity:** 2 carried pieces.
    *   **Slot 1:** Can carry a **Tank (t/T)**.
    *   **Slot 2:** Can carry a **Commander (c/C)**, **Infantry (i/I)**, or **Militia (m/M)**.
    *   **Example FEN:** `(ftm)` - Air Force carrying a Tank and a Militia.

*   **Headquarter (h/H):**
    *   **Maximum Capacity:** 1 carried piece.
    *   **Slot 1:** Can carry a **Commander (c/C)**.
    *   **Example FEN:** `(hc)` - Headquarter carrying a Commander.

**Differences from Standard Chess FEN**

*   **Piece Set:** Commander Chess uses a different and larger set of pieces compared to standard chess.
*   **Color Encoding:** Uses "blue" and "red" instead of "white" and "black," represented by lowercase and uppercase respectively, similar to standard FEN but with different color names.
*   **Promotion Notation:** Promotion is indicated by a `+` *before* the piece letter, which is a minor variation from some chess FEN conventions.
*   **Carrying Pieces:** The unique feature of carrying pieces in Commander Chess requires a special notation using parentheses, which is not present in standard chess FEN.
*   **Board Size:** Commander Chess may use a different board size (11x10 as indicated by the initial FEN), while standard chess is 8x8. The FEN format adapts to represent this larger board.

**Conclusion**

Commander Chess FEN provides a concise and unambiguous way to represent game positions, incorporating its unique pieces and mechanics like carrying. Understanding FEN is essential for saving, sharing, and analyzing Commander Chess games using digital tools and resources.
