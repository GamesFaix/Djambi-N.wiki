## Djambi-N

### Mid 2018 to present

This started as an experiment to see if I could come up with a unified coordinate system to describe the cells of a 3-, 4-, or more-sided Djambi board. After I had a coordinate system on paper, I tried to create a generic algorithm to draw any board in a browser with JavaScript.

After I got that working with less effort than expected, I started planning how to make an online version of Djambi, with support for boards of 3 to 8 sides. I started working on the API, which included a lot of the logic from V3 translated from C# to F#.

This new version had the placeholder name _Djambi-N_ until the fall of 2019 when _Apex_ was chosen. The name _Apex_ was chosen to emphasize the importance of the center cell and the optical illusion of the board as a "wrinkled" mountain from a bird's eye view. Later in 2020 it was renamed back to _Djambi-N_.

At a high level, the core architecture of Djambi-N has not changed much: a SQL database, a REST API in F#, and a TypeScript browser client. But everything else has changed at least once. The API has shifted from the Giraffe framework to basic ASP.NET Core, from using Dapper to call stored procedures to using Entity Framework Core. MariaDB has replaced SQL Server. The web client has been completely rewritten twice so far. The first web client was just enough JavaScript and HTML to use the API to create a user, sign in, and start a game. The second client was made using React and TypeScript and was playable, although it had numerous bugs managing state between pages. The third and current client was rewritten with Redux thrown into the mix to manage state better. Numerous other bugs or design problems were also fixed in the third client. A new mobile-friendly client (#4) is on the way.

___

## Djambi v3

### Late 2017 to early 2018

This is where the current GitHub repository starts.

This was a functional desktop hot-seat version of the original Djambi board game (4-sided only), created with C# and WPF.

After I had the WPF client basically working, I tried to re-learn Unity3D and implement a client that used the same libraries. The Unity client didn't get very far.

I also experimented with an Android client in Kotlin, but didn't get very far.

If you go back to the first tagged release in the repository, you can find the WPF desktop version. It works pretty well.

Once the V3 WPF version was playable, I was playtesting it with my wife. She didn't like the color scheme, so I added swappable themes. Her theme, _Hotdogtown_, was the only alternate theme created for V3.
___

## Djambi v2

### Early 2017

Abandoned attempt at improved desktop hot-seat version of the original Djambi board game (4-sided board only), created with F#.

___

## Spin-off

### [Heart of Attack (a.k.a. Fantasy Battle Deluxe)](https://github.com/JamesFaix/Apex/wiki/Heart-Of-Attack)

___

## Cardboard iterations

### Summer to winter 2011

During 2011, I did a lot of iteration on the board game. This overlapped with the creation of Djambi v1.

- Created the current 3-sided board with posterboard, inspired by [The Martian Chessboard](http://www.ee0r.com/tri-chess/).
- I realized you could tile six 3-sided boards together to make a giant hexagon board. So, I created 5 more copies of the 3-sided board to try it out.
- The new board had a lot of extra room, so I started coming up with additional pieces, like one that could turn a Corpse back into a living piece.
- Started planning a Djambi-like game on a cube board. This is impractical in a physical form, but was later realized in [Fantasy Battle Deluxe](https://github.com/JamesFaix/Apex/wiki/Heart-Of-Attack).
- Started planning a Djambi-like game where each player would have a slightly different set of pieces with different abilities. This also evolved into _FBD_.

None of this had a name at the time. Some of this may influence future Apex features.

___

## Djambi v1

### Summer to fall 2011

Semi-functional desktop hot-seat version of the original Djambi board game, using [YoYo GameMaker](https://www.yoyogames.com/gamemaker).

___

## Discovery

### Spring 2011

I stumbled upon the [Wikipedia article on the Djambi board game](https://en.wikipedia.org/wiki/Djambi) via [StumbleUpon](https://www.stumbleupon.com/). It looked fun, so I created a really ugly cardboard board and piece set. I played with some friends, we immediately liked it, and so we made a nicer looking posterboard set.
