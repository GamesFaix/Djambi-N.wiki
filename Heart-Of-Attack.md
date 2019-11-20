## Heart of Attack

### Winter 2011 to spring 2014

_Heart of Attack_ (originally called _Fantasy Battle Deluxe_) was a partially [Djambi](http://wikipedia.org/djambi)-inspired strategy game, created with Unity3D and C#.

Since before I started working on [V1](https://github.com/JamesFaix/Apex/wiki/Project-History#V1), several friends and I would throw around lots of different video game ideas. We had no plans on actually creating any of them, it was just something fun to think about. None of us knew the first thing about game development. The closest I could do was sound design and some basic HTML, and one of us was well versed in graphics compositing.

One friend had an idea for a fighting game called _Mythopoeia_, where players would play as different mythological creatures or characters from cultures around the world. Inspired by that and _Djambi_, we came up with the idea for a turn-based "tactics" strategy game called _Fantasy Battle Deluxe_. After I had some game development experience from V1, I thought it would be fun to create an original game. Of all our ideas, _FBD_ seemed the most feasible, if not the best.

The gist of _FBD_ was a turn-based, somewhat board-game-ish, strategy game where each player had a different set of pieces. The piece sets (called _factions_) would be balanced against each other, but each would encourage the player to play with a different style (similar to [_Pokemon_ types](https://github.com/JamesFaix/Apex/wiki/Heart-Of-Attack) or [_Magic the Gathering_ colors](https://medium.com/s/story/the-mtg-color-wheel-c9700a7cf36d)). Each faction's pieces would be characters from a different sci-fi or fantasy sub-genre (ex: futuristic anime robots vs. orcs & dragons). It was a complicated mix of _Djambi_, _Magic the Gathering_, _Final Fantasy Tactics_, and _Starcraft_.

By the time I was done V1, I was already feeling the limits of what GameMaker could do. Late in 2011, I heard about Unity3D and started learning how to use it with UnityScript to implement _FBD_. For a little while, I was really just learning Unity3D and programming basics, so the development of the game was much more focused on game mechanics and the themes of the different factions, characters, and content themes. We created a cardboard version in 2012 before the Unity3D version was playable to test out mechanics and do some early balancing. Managing such a complicated game on cardboard was painfully slow.

The name _Fantasy Battle Deluxe_ started out as a placeholder, meant to sound like something awkwardly translated from Japanese, but we got attached to it. As we enriched the faction themes more, the awkward Japanese translation feel got mixed with a heavy dose of wordplay jokes (ex: a zombie piece called _Recyclops_, created by reanimating a _Corpse_). Once the majority of things had wordplay names (maybe around 2013), we renamed the game to _Heart of Attack_.

Like _Djambi_, each player in _FBD/HOA_ has one special piece, which if it is killed, that player loses. These may have originally been called _Chiefs_ after Djambi, but went through other names including _Champion_. When the game was renamed to _Heart of Attack_ these pieces were renamed _Attack Kings_. Also like _Djambi_, when pieces die in _HOA_ they turn into a _Corpse_...at least, most pieces in _HOA_ do. There were a few exceptions, like a _Phoenix_ piece which turned into an _Ashes_ piece, which would later be reborn into another _Phoenix_. The most significant exception however, was that each different _Attack King_ turned into a different special piece when it died. An ex-_Attack King_ piece, or _Heart of Attack_, could be captured by another _Attack King_ (and only an _Attack King_), which would give that player some of the advantages (and disadvantages) that the conquered faction had.

There were numerous other complicated game mechanics, some of which stayed throughout the whole development run, but many were added or removed. In retrospect as a professional software developer now, I am amazed at how far I got. Here is a partial list:

- Pieces could each do 3 to 9 different actions, not just _move_ or _kill_ like Djambi.
- Each player starts with just their _Attack King_ on the board. Three of an _Attack King_'s actions were to create different other pieces for the faction.
- There was an unconventional turn cycle, inspired by _Djambi_'s and an [early edition](https://boardgames.stackexchange.com/questions/48870/can-anyone-provide-a-citation-for-the-existence-of-pre-alpha-mtg-rules-about-an) of the _Magic the Gathering_ combat rules I once read about. Instead of a cycle of player turns, there was a cycle of piece turns. (The owning player would of course decide what to do with those turns.) Pieces had an _Initiative_ property, and pieces with a higher _Initiative_ could sometimes skip past pieces with lower _Initiative_ in the cycle.
- Pieces had health and did damage to reduce each others' health, rather than killing in one strike like _Djambi_.
- There were _Flying_ and _Ground_ pieces; one of each could occupy the same cell. (Eventually there was also a _Buried_ and _Ethereal_ plane.)
- For a while there was a distinction between _Biological_ and _Mechanical_ pieces. This could be used by a piece with a lightning attack action that would deal bonus damage to _Mechanical_ pieces.
- We considered a day/night mechanic, where every X turns the game would switch from day to night mode. Some pieces might get bonuses or deficits during day or night. This was never implemented or considered canon.
- The game was originally intended to be played on a cube board. I actually got this working in Unity3D, but there were a few usability issues. A big one was that you can only ever really see half of the surface of a cube, which makes it tough to strategize and requires lots of rotating the model. Another was getting the camera angle to not look weird and pieces to not intersect the cube. After a little testing with the cube, we downsized to just a square board. The new board system was designed to support rectangles of any dimensions, so you could pick larger boards for more players or slower games.
- We started with 8 factions, which did get implemented, and had detailed plans for an expansion pack of 8 more.
- One faction's strategy was all about tampering with the turn cycle. (They had a time-traveling cowboy theme.)
- One piece could create _Portal_ pieces, which worked like portals from the game _Portal_.
- One piece occuppied a 2x2 block of cells.
- One of the un-implemented expansion factions had a long _Centipede_-like piece.
- Several pieces had fire attack actions that would damage a piece, and then the fire would spread and deal less damage to neighboring pieces, recursively.
- Several pieces had poison attacks that did incremental damage to one piece over several turns.
- Several pieces had explosive attacks that damaged all pieces in an area.
- Many pieces could move over other pieces (jumping/burrowing) or attack over other pieces (catapult).
- There was a whole range of _Obstacle_ pieces that started on the board and got in the way. Some like _Mountains_ were permanent, others like _Trees_ could be destroyed in some ways.
- Lava or quicksand cells that pieces could push other pieces into.

The game made it to a playable (but buggy) hot-seat alpha state, with really rough graphics and some content for the first 8 factions not being completed. Eventually implementing all these features made me pretty good a programming and I decided to focus my time on making software development a career. Development on _HOA_ stopped, and I didn't do any game development projects for about 3 years.

[Back to project history](https://github.com/JamesFaix/Apex/wiki/Project-History#Spin-Off)
