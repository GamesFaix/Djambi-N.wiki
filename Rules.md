# Djambi-N

Djambi-N is an online strategy board game for 2 to 8 players. It is somewhat similar to [_Chess_](http://wikipedia.org/chess), and a direct descendant of [_Djambi_](http://wikipedia.org/djambi).

## Outline

  1. [The boards](#1-the-boards)
      1. [Multiple boards](#1-1-multiple-boards)
      2. [Square-ish](#1-2-square-ish)
      3. [Regions](#1-3-regions)
      4. [Paths](#1-4-paths)
      5. [The Apex and paths](#1-5-the-apex-and-paths)
  2. [Players](#2-players)
  3. [Turns](#3-turns)
  4. [Pieces](#4-pieces)
      1. [Movement](#4-1-movement)
      2. [Death](#4-2-death)
      3. [Starting positions](#4-3-starting-positions)
      4. [Control](#4-4-control)
      5. [Piece types](#4-5-piece-types)
      6. [The Apex and pieces](#4-6-the-apex-and-pieces)
      7. [Abandoning](#4-7-abandoning)
      8. [Enlisting](#4-8-enlisting)
  5. [Rising to power](#5-rising-to-power)
  6. [Conceding](#6-conceding)
  7. [Draws](#7-draws)
  8. [Neutral players](#8-neutral-players)
  9. [Comparison to similar games](#9-comparison-to-similar-games)
      1. [Djambi](#9-1-djambi)
      2. [Chess](#9-2-chess)

___

## 1 The boards

### 1-1 Multiple boards

Djambi-N can be played on one of several different boards. Each board is a different shape, but they are all divided into cells in a similar way. The same rules apply when playing on any board, with one minor [exception](#1-5-the-apex-and-paths).

<table>
    <tbody>
        <tr>
            <td>
                3-Board
            </td>
            <td>
                4-Board
            </td>
            <td>
                5-Board
            </td>
        </tr>
        <tr>
            <td>
                <img src="images/3board.png" width="200"/>
            </td>
            <td>
                <img src="images/4board.png" width="200"/>
            </td>
            <td>
                <img src="images/5board.png" width="200"/>
            </td>
        </tr>
        <tr>
            <td>
                6-Board
            </td>
            <td>
                7-Board
            </td>
            <td>
                8-Board
            </td>
        </tr>
        <tr>
            <td>
                <img src="images/6board.png" width="200"/>
            </td>
            <td>
                <img src="images/7board.png" width="200"/>
            </td>
            <td>
                <img src="images/8board.png" width="200"/>
            </td>
        </tr>
    </tbody>
</table>

### 1-2 Square-ish

Except for the center cell, each cell on any board is _square-ish_. The cells might not look like squares, but each is surrounded by 8 other cells (left, right, up, down, 4 diagonal), unless it is on the edge of the board.

The center cell, called _The Apex_, is not always square-ish. _The Apex_ is also special in other ways, but more on that later.[1](#1-5-the-apex-and-paths),[2](#4-6-the-apex-and-pieces),[3](#5-rising-to-power)

The 4-board is the only board that has actual square cells. This may be easier to try first, for anyone familiar with square-boarded games like _Chess_ or _Checkers_.

Each board has 9 cells per side. For the 4-board, you might describe it as "9x9", making it 1 cell larger than a [_Chess_](https://en.wikipedia.org/wiki/Chess)board and 1 smaller than [_Chutes and Ladders_](https://en.wikipedia.org/wiki/Snakes_and_Ladders).

<img src="images/chess.png" width="160"/>

<img src="images/4board-game-start.png" width="180"/>

<img src="images/chutes-and-ladders.png" width="200"/>

### 1-3 Regions

The 3-board is basically a 4-board, with almost one quarter (5x4 cells) cut out and the new edges taped together.

[ TODO: Add example image ]

These 5x4 almost-quarters are called _regions_. The 5-board is like a 4-board with an extra region inserted between two other regions. The 8-board is like a whole 4-board inserted into a 4-board.

You can also think of a 3-board as a board wrapped around the corner of a cube.

<img src="images/rubiks-chess.jpg" width="200"/>
<img src="images/3board.png" width="200"/>

Similarly, in 3D, the larger boards like the 8-board would have a ruffled shape, like the top of a circus tent.

<img src="images/circus-tent.png" width="200"/>
<img src="images/8board.png" width="200"/>

### 1.4. Paths

Since each cell (except _The Apex_) is square-ish, pieces can move in a straight line in 8 different directions, similar to _Chess_: 4 orthogonal (up, down, left, right), and 4 diagonal (up-left, up-right, down-left, down-right).

<img src="images/8-directions.png" width="400" />

If you were watching an ant walk over a cube or the top of a circus tent, a straight path from its perspective may appear to bend from your perspective. In a similar way, a piece moving in a straight path across regions in Djambi-N may appear to move in a bent path.

<img src="images/8-directions-3board.png" width="400" />
<img src="images/8-directions-5board.png" width="400" />

On a 4-board there is no path bending. On a 3-board paths seem to bend around the center of the board. On the larger boards, paths seem to bend away from the center.

A helpful way to remember how path bending works is that a path ([almost](#1-5-the-apex-and-paths)) always stays diagonal or orthogonal for its entire length. A diagonal path will enter a cell through one corner, and then exit through the opposite corner. An orthogonal path will enter a cell through one side, and exist through the opposite side.

[ TODO: Add example images ]

### 1-5 The Apex and paths

On boards except the 4-board, _The Apex_ is the only cell that is not square-ish. On the 3-board it's triangle-ish, and there are 6 directions a piece can go from it. On the 5-board it's pentagon-ish with 10 directions, and so on.

The only rule that changes for different boards is that on odd boards a path moving diagonally into _The Apex_ will exit orthogonally, and a path moving orthogonally into _The Apex_ will exit diagonally. In these cases, the path is just a straight line.

[ TODO: Add images of paths through apex ]

## 2 Players

Djambi-N can be played by 2 to 8 players, but at least 3 is recommended. Each board supports a maximum number of players equal to its number of sides. The 3-board can be used by 2 to 3 players, the 7-board can be used by 2-7 players, etc.

More than 2 players is recommended because it changes the way you have to play. In a 2-player game you can focus all your energy on defeating one opponent. In a multi-player game you have to worry about one enemy out-flanking you while you try to attack another.

Like many multi-player games, Djambi-N also allows alliances and double-crossing your allies. The objective of the game is to be the last player with a living piece on the board. So, eventually all alliances must be broken.

## 3 Turns

Like most board games, players take turns. Each turn, that player must move one of their pieces, similar to _Chess_ or _Checkers_.

If a player has [0 possible moves](#4-7-abandoning) at the beginning of their turn, that player loses.

Players cannot pass on their turn. If there are only bad options, the player must pick one.

The starting order of player turns is random. Unlike most board games, the turn order can [change](#5-rising-to-power) over time.

## 4 Pieces

### 4-1 Movement

All pieces in _Djambi-N_ can move in all directions. This is unlike _Chess_ where most pieces have some direction restrictions.

No pieces can jump over other pieces, like a _Knight_ in _Chess_.

Most pieces can move any number of cells in a straight path. The _Thug_ is the only piece with a distance limit; it can only move up to 2 cells per turn.

### 4-2 Death

Pieces never leave the board like in _Chess_ or _Checkers_. Pieces can be _killed_, which turns them into a _Corpse_ piece. _Corpses_ cannot be controlled by any players, but they can be used as a fortifications. Towards the end of a game, there will be more _Corpses_ than living pieces on the board and movement will get harder.

### 4-3 Starting positions

Each player starts the game with 9 pieces: 1 _Conduit_, 1 _Diplomat_, 1 _Scientist_, 1 _Reaper_, 1 _Hunter_, and 4 _Thugs_.

Each player's pieces start arranged in a 3x3 square in a different corner of the board. Corners are chosen at random.

<img src="images/starting-layout.png" width="200"/>

The _Conduit_ goes in the outside corner of the square, _Diplomat_ in the center, _Reaper_ in the inside corner, _Thugs_ in the remaining cells on the inside edges of the square, and _Hunter_ and _Scientist_ in the two remaining cells. Each player's _Hunter_ should face the next player's _Scientist_.

### 4-4 Control

The player that controls a piece is called that piece's _controller_. Pieces with the same controller are _friendly_ pieces; pieces with different controllers are _enemy_ pieces. Even though players can form alliances, the pieces controlled by different allied players are still considered enemy pieces not friendly pieces.

### 4-5 Piece types

#### 4-5-1 Conduit

<img src="images/chief.png" width="50"/>

The _Conduit_ is the most important piece. If your _Conduit_ is killed, you lose.

_Conduits_ can move to any empty cell, or a cell containing an enemy piece. If the destination cell contains an enemy piece, that piece is killed and the _Conduit_'s controller puts the _Corpse_ in any empty cell on the board, except _The Apex_.

_Conduits_ are the only piece that can move to _The Apex_ and stay there. [More on this later.](#4-6-the-apex-and-pieces)

#### 4-5-2 Thug

<img src="images/thug.png" width="50"/>

The _Thug_ is the least important piece. You get several of them, and they are slower than other pieces.

_Thugs_ can move into any empty cell , or a cell containing an enemy piece, except _The Apex_. If the destination cell contains an enemy piece, that piece is killed and the _Thug_'s controller puts the _Corpse_ in any empty cell on the board, except _The Apex_.

_Thugs_ cannot move to _The Apex_, but they can pass through it to another cell.

_Thugs_ cannot kill a _Conduit_ in _The Apex_.

_Thugs_ are the only piece that has a movement distance limit; they can only move 2 cells per turn.

#### 4-5-3 Diplomat

<img src="images/diplomat.png" width="50"/>

The _Diplomat_ can be used for bargaining or creating chaos.

_Diplomats_ can move into any empty cell, or a cell containing an enemy piece. If the destination cell contains an enemy piece, that piece stays alive and the _Diplomat_'s controller puts the piece in any empty cell on the board. A _Diplomat_ may put a _Conduit_ in _The Apex_ this way, but no other pieces can be put in _The Apex_.

_Diplomats_ cannot move friendly pieces.

#### 4-5-4 Reaper

<img src="images/gravedigger.png" width="50"/>

The _Reaper_ can be used to block enemies or unblock yourself.

_Reapers_ can move into any empty cell, or a cell containing a _Corpse_. If the destination cell contains a _Corpse_, the _Reaper_'s controller puts the _Corpse_ in any empty cell on the board, except _The Apex_.

Because the game starts with 0 _Corpses_ on the board, but most pieces turn into _Corpses_ during the game, _Reapers_ start off useless and get more valuable over time.

#### 4-5-5 Scientist

<img src="images/reporter.png" width="50"/>

The _Scientist_ is one of the strongest offensive pieces (along with the _Hunter_).

_Scientists_ can move into any empty cell, except _The Apex_. After a _Scientist_ moves, if there are any enemy pieces in cells neighboring the destination cell, the _Scientist_'s controller chooses one of those enemy pieces to kill. The _Corpse_ is not moved and stays in the same cell. A neighboring cell is any cell that is 1 cell away in any direction. (This is the only way a _Corpse_ can end up in _The Apex_.)

#### 4-5-6 Hunter

<img src="images/assassin.png" width="50"/>

The _Hunter_ is another strong offensive piece.

_Hunters_ can move into any empty cell, or a cell containing an enemy piece. If the destination cell contains an enemy piece, that piece is killed and moved to the cell the _Hunter_ was in at the start of the turn.

#### 4-5-7. Corpse

<img src="images/corpse.png" width="50"/>

_Corpses_ cannot be controlled by any player, but they can be moved by _Reapers_. Other pieces turn into _Corpses_ when they are killed.

### 4-6 The Apex and pieces

Except for a few special cases, only _Conduits_ can move to _The Apex_. Any piece may move through _The Apex_, if it is empty, to another cell.

Special cases when non-Conduit pieces can move to the apex:

- _Diplomats_ can move to _The Apex_ to remove a _Conduit_ that is there. (No other living piece could be in _The Apex_ to remove.)
- _Reapers_ can move to _The Apex_ to remove a _Corpse_, which can be left there if a _Scientist_ kills a _Conduit_ in _The Apex_.
- _Hunters_ can move to _The Apex_ to kill a _Conduit_ that is there.

When one of these pieces moves to _The Apex_ in one of these cases, that piece's controller gets a second move in the same turn, which must be used to move that piece in a straight path to an empty cell.

### 4-7 Abandoning

Abandoned pieces are living pieces that used to be controlled by a player, but are no longer controlled by any player. _Corpses_ are not abandoned pieces.

If a _Conduit_ that is not in _The Apex_ is surrounded on all sides by _Corpses_, that _Conduit_ is killed and its friendly pieces are abandoned.

If a player has 0 possible moves at the start of their turn, their _Conduit_ is killed and all of their other pieces are abandoned.

Players can use their pieces to kill or move abandoned pieces like other enemy pieces.

### 4-8 Enlisting

When a player takes control of a piece, it is called _enlisting_.

When a piece kills a _Conduit_, that piece's controller enlists all of that _Conduit_'s friendly pieces. (Killing a _Conduit_ indirectly by using a _Reaper_ to [surround](#4-7-abandoning) it with _Corpses_ does not count.)

When a _Conduit_ moves to _The Apex_ (either willingly or by _Diplomat_), its controller enlists all abandoned pieces on the board. These pieces stay under that player's control, even after the _Conduit_ leaves _The Apex_.

## 5 Rising to power

When a _Conduit_ moves to _The Apex_, if there are 3 or more living players, that _Conduit_'s controller _rises to power_. Once a player has risen to power, they are _in power_ until they _fall from power_.

A player in power gets to take additional turns between each other player's turn. If the turn order in a 3-player game is (A, B, C) and A rises to power, the turn order becomes (A, B, A, C).

[ TODO: Add image of normal turn cycle ]

[ TODO: Add image of turn cycle with player in power ]

If the turn order in an 8-player game is (A, B, C, D, E, F, G, H) and A rises to power, it becomes (A, B, A, C, A, D, A, E, A, F, A, G, A, H). A now takes 7 times more turns than everyone else.

When a player rises to power, it's a good idea for all other players to stop what they are doing and work together to oust the player in power.

The player in power cannot take 2 turns in a row. If any other player is eliminated, the player in power takes one less turn per cycle.

If there are only 2 living players left, players cannot rise to power. In this case, there is nowhere in the turn order to insert additional turns without giving a player 2 turns in a row. This also helps to make the "final showdown" more fair.

A player can use their _Diplomat_ to move another player's _Conduit_ to _The Apex_, causing the _Conduit_'s controller to rise to power (if there are 3+ living players). This is a powerful and dangerous diplomacy tool.

Players fall from power when either:

- Their _Conduit_ moves out of _The Apex_ (either willingly or by _Diplomat_).

- A player is eliminated, which results in only 2 living players remaining.

- The player in power is eliminated.

## 6 Conceding

In a multi-player game it is likely that one player may want to quit while other players still want to play. Players can concede at any time, even during other players' turns.

If a player concedes during their own turn, they are eliminated and all their pieces are [abandoned](#4-7-abandoning).

If a player concedes when it is not their turn, nothing happens until it is their turn. When their turn starts, they are eliminated and their pieces are abandoned. The reason that the effects are delayed is because the effects of conceding could change what moves are legal for the current player's turn.

## 7 Draws

It's possible for all players to get into an un-winnable situation in Djambi-N. For example, if there was a wall of _Corpses_ across the board separating players and no player had a _Reaper_ to move the wall or _Diplomat_ to move pieces over the wall.

[ TODO: Add image of example ]

To deal with this kind of situation, players can accept a draw. This can be done at any time, even during other players' turns. If all living players accept a draw, the game ends and nobody wins. Any players who were eliminated before the draw still lose.

## 8 Neutral players

If you don't have enough players to fill the board (3 players for a 3-board, 5 for a 5-board, etc.), _neutral players_ will fill any remaining player slots.

Neutral players start with the same set of pieces as other players, but do not take turns and will always accept a draw.

Neutral players are there so that:

- Normal players can kill a neutral player's _Conduit_ and [enlist](#4-8-enlisting) the rest of their pieces.
- The number of empty cells on the board stays the same.

Often when there are neutral players in a game, the game will start with the normal players fighting to enlist as many neutral pieces as possible, before facing off against each other.

## 9 Comparison to similar games

### 9-1 [Djambi](http://en.wikipedia.org/djambi)

There are only a few minor differences between Djambi-N and Djambi.

#### Terminology

Djambi was created by a French political science professor, with a theme of 20th century global politics. Djambi-N has a sci-fi "king of the mountain" theme, so a lot of the terminology has been replaced.

| Djambi | Djambi-N |
|-|-|
|The Maze|[The Apex](#1-5-the-apex-and-paths)|
|Chief|[Conduit](#4-5-1-conduit)|
|Militant|[Thug](#4-5-2-thug)|
|Diplomat|[Diplomat](#4-5-3-diplomat)|
|Necromobile|[Reaper](#4-5-4-gravedigger)|
|Reporter|[Scientist](#4-5-5-scientist)|
|Assassin|[Hunter](#4-5-6-hunter)|
|Corpse|[Corpse](#4-5-7-corpse)|

#### Different boards

- Djambi only included the 4-board. Djambi-N introduces other [board types](#1-the-boards).
- In Djambi, pieces start arranged on the board so that _Assassins_ are facing _Assassins_ and _Reporters_ are facing _Reporters_. This layout works on even board (4-board, 6-board, 8-board) with mirror symmetries, but isn't possible on odd boards that only have radial symmetry. Because of this, in Djambi-N, [_Scientists_ face _Hunters_](#4-3-starting-positions), and vice versa.
- In Djambi, _Reporters_ can only attack pieces that are orthogonal to their destination cell. In DJambi-N, [_Scientists_](#4-5-5-scientist) can attack diagonally as well. I noticed that new players were stumbling over this Djambi rule, likely because it is the only case where directions are restricted. Since Djambi-N is already challenging players' sense of direction, I loosened this rule to allow all directions.

#### Clarifications

- The Djambi rules (or at least English translations) do not have a very clear definition for what counts as a _Chief_ being surrounded by _Corpses_. Djambi-N [defines](#4-7-abandoning) this as only when a _Conduit_ is neighbored on all sides by _Corpses_ or the edge of the board.
- Djambi-N adds the [rule](#3-turns) that players must move on their turn. Djambi does not specify if passing is allowed or disallowed.
- Djambi-N adds the rule that players lose when they have [0 possible moves](#4-7-abandoning). (If you must move on your turn, something must happen when you cannot move.) This is also meant to serve the vague intent of the Djambi rule about being surrounded by _Corpses_, in the case that the only pieces you have left are clustered together behind _Corpses_.
- Djambi-N adds specific rules for how [conceding](#6-conceding) or accepting a [draw](#7-draws) work. Djambi can result in un-winnable situations. For example, if there is a wall of _Corpses_ across the board and no players have _Reapers_ to move the _Corpses_ or _Diplomats_ to move pieces over the wall. In this case, no _Conduits_ are surrounded, but no player can eliminate another player. Official rules for this are less important for in-person board games than online games with players who may not know each other.

### 9-2 [Chess](http://en.wikipedia.org/chess)

There are too many differences between _Chess_ and _Djambi-N_ to list all of them. Here are some key differences:

- __Multi-player vs 2-player:__ This fundamental difference motivates many of the other differences between the two. In a multi-player game there are multiple enemies in different directions, so in _Djambi-N_ all pieces can move in any direction. In _Chess_ there is only one enemy, so it makes sense that some pieces can only charge forward. Movement in any direction makes different board shapes more practical.

- __Boards vs Board:__ _Chess_ is played on an 8x8 board; _Djambi-N_ is played on different 9-cell-per-side [boards](#1-the-boards).

- __Killing vs Capturing:__ In _Chess_ pieces capture enemy pieces, which removes them from the board. In _Djambi-N_, pieces [kill](#4-2-death) enemy pieces, which turns the piece into a _Corpse_ piece. In _Chess_ the board gets emptier over time, which changes possible strategies. In _Djambi-N_ the board gets blocked up with _Corpses_ that limit movement, which changes strategies differently.

- __Killing vs Checkmate:__ In _Chess_, _King_ pieces are never captured. If they could be captured, the are _in check_ and the player must make a move to get _out of check_. If a player cannot get _out of check_, they are in _checkmate_ and lose. In _Djambi-N_, _Conduits_ can be killed and put in danger just like any other piece. You can get away with endangering your _Conduit_ sometimes, because a player that could kill it might be more concerned with a third player than you.
