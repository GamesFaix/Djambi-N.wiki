# Project history

## V4

### Mid 2018 to present

This started as an experiment to see if I could render the 3-sided board in a browser with JavaScript. After I got that working with less effort than expected, I started planning how to make an online version of Djambi, with support for boards of 3 to 8 sides. I started working on the API, which included a lot of the logic from V3 translated from C# to F#.

Since V4 was started, there haven't been any huge overhauls of the API (although each part has probably been replaced at least once). The web client has been completely rewritten twice so far. The first web client was just enough JavaScript and HTML to use the API to create a user, sign in, and start a game. The second client was made using React and TypeScript and was playable, although it had numerous bugs managing state between pages. The third and current client was rewritten with Redux thrown into the mix to manage state better. Numerous other bugs or design problems were also fixed in the third client.

Once V4 gets to the milestone of an online playable alpha, a more conventional semantic versioning system will be used, starting with _V5_.
___

## V3

### Late 2017 to early 2018

This is where the current GitHub repository starts.

This was a functional desktop host-seat version of the original Djambi board game (4-sided only), created with C# and WPF. After I had the WPF client basically working, I tried to re-learn Unity3D and implement a client that used the same libraries. The Unity client didn't get very far. I also experimented with an Android client in Kotlin, but didn't get very far. If you go back to the first tagged release in the repository, you can find the WPF desktop version. It works pretty well.

___

## V2

### Early 2017

Abandoned attempt at improved desktop hot-seat version of the original Djambi board game (4-sided board only), created with F#.

___

## Fantasy Battle Deluxe (a.k.a. Heart of Attack)

### Winter 2011 to spring 2014

Since before I started working on V1, several friends and I would throw around lots of different video game ideas. We had no plans on actually creating any of them, it was just something fun to think about. None of us knew the first thing about game development. The closest I could do was sound design and some basic HTML, and one of us was well versed in graphics compositing. But we were very experienced gamers.

One friend had an idea for a fighting game where players would play as different mythological creatures or characters from cultures around the world. Inspired by that and Djambi, we came up with the idea for a turn-based "tactics" strategy game called _Fantasy Battle Deluxe_. After I had some game development experience from V1, I thought it would be fun to create an original game. Of all our ideas, _FBD_ seemed the most feasible, if not the best.

The gist of _FBD_ was a turn-based, somewhat board-game-ish, strategy game where each player had a different set of pieces. The piece sets (called _factions_) would be balanced against each other, but each would encourage the player to play with a different style (similar to _Pokemon_ types or _Magic the Gathering_ colors). Each faction's pieces would be characters from a different sci-fi or fantasy sub-genre (ex: futuristic anime robots vs. orcs & dragons).

By the time I was done V1, I was already feeling the limits of what GameMaker could do. Late in 2011, I heard about Unity3D and started learning how to use it with UnityScript to implement _FBD_. For a little while, I was really just learning Unity3D and programming basics, so the development of the game was much more focused on game mechanics and the themes of the different factions, characters, and content themes. We created a cardboard version in 2012 before the Unity3D version was playable to test out mechanics and do some early balancing. Managing such a complicated game on cardboard was painfully slow.

The name _Fantasy Battle Deluxe_ started out as a placeholder, meant to sound like something awkwardly translated from Japanese, but we got attached to it. As we enriched the faction themes more, the awkward Japanese translation feel got mixed with a heavy dose of wordplay jokes (ex: a zombie piece called _Recyclops_, created by reanimating a _Corpse_). Once the majority of things had wordplay names (maybe around 2013), we renamed the game to _Heart of Attack_.

Like _Djambi_, each player in _FBD/HOA_ has one special piece, which if it is killed, that player loses. These may have originally been called _Chiefs_ after Djambi, but went through other names including _Champion_. When the game was renamed to _Heart of Attack_ these pieces were renamed _Attack Kings_. Also like _Djambi_, when pieces die in _HOA_ they turn into a _Corpse_...at least, most pieces in _HOA_ do. There were a few exceptions, like a _Phoenix_ piece which turned into an _Ashes_ piece, which would later be reborn into another _Phoenix_. The most significant exception however, was that each different _Attack King_ turned into a different special piece when it died. An ex-_Attack King_ piece, or _Heart of Attack_, could be captured by another _Attack King_ (and only an _Attack King_), which would give that player some of the advantages (and disadvantages) that the conquered faction had.

There were numerous other complicated game mechanics, some of which stayed throughout the whole development run, but many were added or removed. In retrospect as a professional software developer now, I am amazed at how far I got. Here is a partial list:

- Pieces could each do 3 to 9 different actions, not just _move_ or _kill_ like Djambi.
- Each player starts with just their _Attack King_ on the board. Three of an _Attack King_'s actions were to create different other pieces for the faction.
- There was an unconventional turn cycle, inspired by _Djambi_'s and an early edition of the _Magic the Gathering_ combat rules I once read about. Instead of a cycle of player turns, there was a cycle of piece turns. (The owning player would of course decide what to do with those turns.) Pieces had an _Initiative_ property, and pieces with a higher _Initiative_ could sometimes skip past pieces with lower _Initiative_ in the cycle.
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
- There was a whole range of _Obstacle_ pieces that started on the board and got in the way. Some like _Mountain_s were permanent, others like _Tree_s could be destroyed in some ways.
- Lava or quicksand cells that pieces could push other pieces into.

Eventually implementing all these features made me pretty good a programming and I decided to focus my time on making software development a career.
___

## Cardboard iterations

### Summer to winter 2011

During 2011, I did a lot of iteration on the board game. This overlapped with the creation of V1.

- Created the current 3-sided board with posterboard, inspired by another 3-sided chess variation I found online. [Link needed]
- I realized you could tile six 3-sided boards together to make a giant hexagon board. So, I created 5 more copies of the 3-sided board to try it out.
- The new board had a lot of extra room, so I started coming up with additional pieces, like one that could turn a Corpse back into a living piece.
- Started planning a Djambi-like game on a cube board. This is impractical in a physical form, and didn't get further than sketches.
- Started planning a Djambi-like game where each player would have a slightly different set of pieces with different abilities.

None of this had a name at the time. Some of this may influence future Djambi-N features.

___

## V1

### Summer to fall 2011

Semi-functional desktop hot-seat version of the original Djambi board game, using [YoYo GameMaker](https://www.yoyogames.com/gamemaker).

___

## Discovery

### Spring 2011

I stumbled upon the [Wikipedia article on the Djambi board game](https://en.wikipedia.org/wiki/Djambi) via [StumbleUpon](https://www.stumbleupon.com/). It looked fun, so I created a really ugly cardboard board and piece set. I played with some friends, we immediately liked it, and so we made a nicer looking posterboard set.
