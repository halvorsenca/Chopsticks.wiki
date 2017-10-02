Welcome to the Chopsticks wiki!
Consider the Chopsticks hand game: https://en.wikipedia.org/wiki/Chopsticks_(hand_game)
We will consider the original game with each player having two hands with ﬁve ﬁngers. There are several variations of the game, we will focus on this one:
* A player cannot transfer points between their own hands (i.e., no splits) 
* A dead hand can never come back to life (no zombies) 
* The performance measure is that winner receives e−d where d is the number of moves in the game.

You will consider two versions of the game. In the original, both players have two hands of ﬁve ﬁngers. In addition, consider the game for players with three hands of ﬁve ﬁngers. In both cases, all hands start with one ﬁgure extended.
Design a rational agent for both games that maximizes its expected performance. If it can it win it should. And, it should minimize the number of moves until it wins.

Questions you should consider:
* How many unique states are there? 
* Does it matter who plays ﬁrst? 
* How deep is the game tree? 
• How many states reachable?

For every state there is at least one optimal action and there aren’t that many states. So, you could implement a table-drive agent. When you ﬁnish, save your table in the following CSV format:

state,action 1 1 1 1 0,0 2 ...

where
state = player0_left player0_right player1_left player1_right current_player
action = tapper tapped
where the values for ‘tapper’ and ‘tapped’ are encoded:
0 = player0_left 1 = player0_right 2 = player1_left 3 = player1_right


This is modiﬁed to accommodate the extra hands in the game variant:
The CSV format:
state,action 1 1 1 1 1 1 0,0 3 ...
where

state = player0_left player0_center player0_right player1_left player1_center player1_right current_player
action = tapper tapped
where the values for ‘tapper’ and ‘tapped’ are encoded:
0 = player0_left 1 = player0_center 2 = player0_right 3 = player1_left 4 = player1_center 5 = player1_right