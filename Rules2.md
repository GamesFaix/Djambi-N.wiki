# Djambi-N

Djambi-N is an online strategy board game for 2 to 8 players. It is somewhat similar to _Chess_ [link], and a direct descendant of _Djambi_ [link].

## The board

Djambi-N can be played on one of several different boards. Each board is a different shape, but they are all divided into cells in a similar way. With one small exception [link], the same rules apply when playing on any board.

[3-board image] [4-board image] [5-board image]

[6-board image] [7-board image] [8-board image]

Except the center cell, each cell is square-ish. The cells might not look like squares, but each is surrounded by 8 other cells (left, right, up, down, 4 diagonal), unless it is on the edge of the board.

The center cell, called _The Seat_, is pretty special. More on _The Seat_ later. [link]

The 4-board is the only board that has actual square cells. This may be easier to try out first, for anyone familiar with square-boarded games like _Chess_ or _Checkers_.

Each board has 9 cells on each side. For the 4-board, you might describe it as "9x9", making it 1 cell larger than a _Chess_ board and 1 smaller than _Chutes and Ladders_[link].

[chess image] [4-board image] [chutes and ladders image]

### Regions

The 3-board is basically a 4-board, with almost one quarter (5x4 cells) cut out and the new edges taped together.

[cut 4-board image]

These 5x4 almost-quarters are called _regions_. The 5-board is like a 4-board with an extra region inserted between two other regions. The 8-board is like a whole 4-board inserted into a 4-board.

You can also think of a 3-board as a board wrapped around the corner of a cube. Similarly, in 3D, the 5-board or larger boards would have a ruffled shape, like the top of a circus tent.

[3D 3-board image] [3D 5-board image]

### Paths

Since each cell (except _The Seat_) is square-ish, pieces can move in a straight line in 8 different directions, similar to _Chess_: 4 orthogonal (up, down, left, right), and 4 diagonal (up-left, up-right, down-left, down-right).

[4-board piece selected image]

If you were watching an ant walk over a cube or the top of a circus tent, a straight path from its perspective may appear to bend from your perspective. In a similar way, a piece moving in a straight path across regions in Djambi-N may appear to move in a bent path.

[3-board piece selected image] [5-board piece selected image]

On a 4-board there is no path bending. On a 3-board paths seem to bend around the center of the board. On the larger boards, paths seem to bend away from the center.

A helpful way to remember how path bending works is that a path (almost [link down]) always stays diagonal or orthogonal for its entire length. A diagonal path will enter a cell through one corner, and then exit through the opposite corner. An orthogonal path will enter a cell through one side, and exist through the opposite side.

[image with highlighted paths]

### The Seat and paths

On boards except the 4-board, _The Seat_ is the only cell that is not square-ish. On the 3-board it's triangle-ish, and there are 6 directions a piece can go from it. On the 5-board it's pentagon-ish with 10 directions, and so on.

The only rule that changes for different boards is that on odd boards a path moving diagonally into _The Seat_ will exit orthogonally, and a path moving orthogonally into _The Seat_ will exit diagonally. In these cases, the path is just a straight line.

[special case path image]

## The players

Djambi-N can be played by 2 to 8 players, but at least 3 is recommended. Each board supports a maximum number of players equal to its number of sides. The 3-board can be used by 2 to 3 players, the 7-board can be used by 2-7 players, etc.

More than 2 players is recommended because it changes the way you have to play. In a 2-player game you can focus all your energy on defeating one opponent. In a multi-player game you have to worry about one enemy out-flanking you while you try to attack another. Like many multi-player games, Djambi-N also allows alliances and double-crossing your allies.

The objective of the game is to be the last player with a living piece on the board. So, eventually all alliances must be broken.

The starting order of player turns is random. Unlike most board games, the turn order can change over time. [link down]

## Turns

Each turn, players must move one piece.

If there are 0 possible moves, that player loses [link down].

Players cannot pass on their turn. If there are only bad options, the player must pick one.

## The pieces

Each player starts the game with 9 pieces: 1 _Chief_, 1 _Diplomat_, 1 _Reporter_, 1 _Gravedigger_, 1 _Assassin_, and 4 _Thugs_.

[piece images]

The player that controls a piece is called that piece's _controller_. Pieces with the same controller are _friendly_ pieces; pieces with different controllers are _enemy_ pieces. Even though players can form alliances, the pieces controlled by different allied players are still considered enemy pieces not friendly pieces.

### Starting positions

Each player's pieces start arranged in a 3x3 square in a different corner of the board. Corners are chosen at random.

The _Chief_ goes in the outside corner of the square, _Diplomat_ in the center, _Gravedigger_ in the inside corner, _Thugs_ in the remaining cells on the inside edge of the square, and _Assassin_ and _Reporter_ in the two remaining cells. Each player's _Assassin_ should face the next player's _Reporter_.

[region with all pieces image]

### Movement

All pieces in _Djambi-N_ can move in all directions. This is unlike _Chess_ where most pieces have some direction restrictions.

No pieces can jump over other pieces, like a _Knight_ in _Chess_.

Most pieces can move any number of cells in a straight path. The _Thug_ is the only piece with a distance limit; it can only move up to 2 cells per turn.

### Corpses

Pieces never leave the board like in _Chess_ or _Checkers_. Pieces can be _killed_, which turns them into a _Corpse_ piece. _Corpses_ cannot be controlled by any players, but they can be used as a fortifications. Towards the end of a game, there will be more _Corpses_ than living pieces on the board and movement will get harder.

### Chief

The _Chief_ is the most important piece. If your _Chief_ is killed, you lose.

_Chiefs_ can move to any empty cell, or a cell containing an enemy piece. If the destination cell contains an enemy piece, that piece is killed and the _Chief_'s controller puts the _Corpse_ in any empty cell on the board, except _The Seat_.

_Chiefs_ are the only piece that can move to _The Seat_ and stay there. (More on this later. [link down])

### Thug

The _Thug_ is the least important piece. You get several of them, and they are slower than other pieces.

_Thugs_ can move into any empty cell , or a cell containing an enemy piece, except _The Seat_. If the destination cell contains an enemy piece, that piece is killed and the _Thug_'s controller puts the _Corpse_ in any empty cell on the board, except _The Seat_.

_Thugs_ cannot move into _The Seat_, except when passing through. They cannot kill a _Chief_ in _The Seat_.

_Thugs_ are the only piece that has a movement distance limit; they can only move 2 cells per turn.

### Diplomat

The _Diplomat_ can be used for bargaining or creating chaos.

_Diplomats_ can move into any empty cell, or a cell containing an enemy piece. If the destination cell contains an enemy piece, that piece stays alive and the _Diplomat_'s controller puts the piece in any empty cell on the board. A _Diplomat_ may put a _Chief_ in _The Seat_ this way, but no other pieces can be put in _The Seat_.

_Diplomats_ cannot move friendly pieces.

### Gravedigger

The _Gravedigger_ can be used to block enemies or unblock yourself.

_Gravediggers_ can move into any empty cell, or a cell containing a _Corpse_. If the destination cell contains a _Corpse_, the _Gravedigger_'s controller puts the _Corpse_ in any empty cell on the board, except _The Seat_.

Because the game starts with 0 _Corpses_ on the board, but most pieces turn into _Corpses_ during the game, _Gravediggers_ start off useless and get more valuable over time.

### Reporter

The _Reporter_ is one of the strongest offensive pieces (along with the _Assassin_).

_Reporters_ can move into any empty cell, except _The Seat_. After a _Reporter_ moves, if there are any enemy pieces in cells neighboring the destination cell, the _Reporter_'s controller chooses one of those enemy pieces to kill. The _Corpse_ is not moved and stays in the same cell. A neighboring cell is any cell that is 1 cell away in any direction. (This is the only way a _Corpse_ can end up in _The Seat_.)

### Assassin

The _Assassin_ is another strong offensive piece.

_Assassins_ can move into any empty cell, or a cell containing an enemy piece. If the destination cell contains an enemy piece, that piece is killed and moved to the cell the _Assassin_ was in at the start of the turn.

### Special cases when non-Chief pieces can move to the seat

- _Diplomats_ can move to _The Seat_ to remove a _Chief_ that is there. (No other living piece could be in _The Seat_ to remove.)
- _Gravediggers_ can move to _The Seat_ to remove a _Corpse_, which can be left there if a _Reporter_ kills a _Chief_ in _The Seat_.
- _Assassins_ can move to _The Seat_ to kill a _Chief_ that is there.

When one of these pieces moves to _The Seat_ in one of these cases, that piece's controller gets a second move in the same turn, which must be used to move that piece in a straight path to an empty cell.

## Other rules

### Abandoned pieces

Abandoned pieces are living pieces that used to be controlled by a player, but are no longer controlled by any player. _Corpses_ are not abandoned pieces.

If a _Chief_ that is not in _The Seat_ is surrounded on all sides by _Corpses_, that _Chief_ is killed and its friendly pieces are abandoned.

If a player has 0 possibly moves at the start of their turn, their _Chief_ is killed and all of their other pieces are abandoned.

Players can use their pieces to kill or move abandoned pieces like other enemy pieces.

### Enlisting pieces

When a player takes control of a piece, it is called _enlisting_.

When a piece kills a _Chief_, that piece's controller enlists all of that _Chief_'s friendly pieces. (Killing a _Chief_ indirectly by using a _Gravedigger_ to surround it with _Corpses_ does not count.)

When a _Chief_ moves to _The Seat_ (either willingly or by _Diplomat_), its controller enlists all abandoned pieces on the board. These pieces stay under that player's control, even after the _Chief_ leaves _The Seat_.

### Rising to power

When a _Chief_ moves to _The Seat_, if there are 3 or more living players, that _Chief_'s controller _rises to power_. Once a player has risen to power, they are _in power_ until they _fall from power_.

A player in power gets to take additional turns between each other player's turn. If the turn order in a 3-player game is (A, B, C) and A rises to power, the turn order becomes (A, B, A, C).

[basic turn cycle image]

[in power turn cycle image]

If the turn order in an 8-player game is (A, B, C, D, E, F, G, H) and A rises to power, it becomes (A, B, A, C, A, D, A, E, A, F, A, G, A, H). A now takes 7 times more turns than everyone else.

When a player rises to power, it's a good idea for all other players to stop what they are doing and work together to oust the player in power.

If there are only 2 living players left, players cannot rise to power. In this case, there is nowhere in the turn order to insert additional turns without giving a player multiple turns in a row. This also helps to make the "final showdown" more fair.

A player can use their _Diplomat_ to move another player's _Chief_ to _The Seat_, causing the _Chief_'s controller to rise to power (if there are 3+ living players). This is a powerful and dangerous diplomacy tool.

Players fall from power when either:

- Their _Chief_ moves out of _The Seat_ (either willingly or by _Diplomat_).

- A player is eliminated, which results in only 2 living players remaining.

- They are eliminated. (You can't have extra turns if you don't have any turns.)

### Accepting a draw

It's possible for all players to get into an un-winnable situation in Djambi-N. For example, if there was a wall of _Corpses_ across the board separating players and no player had a _Gravedigger_ to move the wall or _Diplomat_ to move pieces over the wall.

To deal with this kind of situation, players can accept a draw. This can be done at any time, even during other players' turns. If all living players accept a draw, the game end and nobody wins. Any players who were eliminated before the draw still lose.

### Conceding

In a multi-player game it is likely that one player may want to quit while other players still want to play. Players can concede at any time, even during other players' turns.

If a player concedes during their own turn, they are eliminated and all their pieces are abandoned.

If a player concedes when it is not their turn, nothing happens until it is their turn. When their turn starts, they are eliminated and their pieces are abandoned. The reason that the effects are delayed is because the effects of conceding could change what moves are legal for the current player's turn.

### Neutral players

If you don't have enough players to fill the board (3 players for a 3-board, 5 for a 5-board, etc.), _neutral players_ will fill any remaining player slots.

Neutral players start with the same set of pieces as other players, but do not take turns and will always accept a draw.

Neutral players are there so that:

- Actual players can kill their _Chief_ and enlist the rest of their pieces.
- The number of empty cells on the board stays the same.

Often when there are neutral players in a game, the game starts with the actual players fighting to enlist as many neutral pieces as possible, before facing off against each other.

## Similar games

### Djambi

There are only a few minor differences between Djambi-N and Djambi.

- Different boards
  - Djambi only included the 4-board. Djambi-N introduces other board types. 
  - In Djambi, pieces start arranged on the board so that _Assassins_ are facing _Assassins_ and _Reporters_ are facing _Reporters_. This layout works on even board (4-board, 6-board, 8-board) with mirror symmetries, but isn't possible on odd boards that only have radial symmetry. Because of this, in Djambi-N, _Reporters_ face _Assassins_, and vice versa.
  - In Djambi, _Reporters_ can only attack pieces that are orthogonal to their destination cell. In Djambi-N, they can attack diagonally as well. I noticed that new players were stumbling over this Djambi rule, likely because it is the only case where directions are restricted. Since Djambi-N is already challenging players' sense of direction, I loosened this rule to allow all directions.

- Clarifications
  - The Djambi rules (or at least English translations) do not have a very clear definition for what counts as a _Chief_ being surrounded by _Corpses_. Djambi-N defines this as only when a _Chief_ is neighbored on all sides by _Corpses_ or the edge of the board.
  - Djambi-N adds the rule that players must move on their turn. Djambi does not specify if passing is allowed or disallowed.
  - Djambi-N adds the rule that players lose when they have 0 possible moves. (If you must move on your turn, something must happen when you cannot move.) This is also meant to serve the vague intent of the Djambi rule about being surrounded by _Corpses_, in the case that the only pieces you have left are clustered together behind _Corpses_.
  - Djambi-N adds specific rules for how conceding or accepting a draw work. Djambi can result in un-winnable situations. For example, if there is a wall of _Corpses_ across the board and no players have _Gravediggers_ to move the _Corpses_ or _Diplomats_ to move pieces over the wall. In this case, no _Chiefs_ are surrounded, but no player can eliminate another player. Official rules for this are less important for in-person board games than online games with players who may not know each other.

### Chess



## Glossary