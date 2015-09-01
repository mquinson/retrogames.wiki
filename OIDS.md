This one is an open project. The only instruction consists in two
videos presenting the gameplay of the OIDS game, a block buster of the
late eighties (click on the images). 

[![OIDS gameplay](http://img.youtube.com/vi/WxhmMGLVjQ4/0.jpg)](https://www.youtube.com/embed/WxhmMGLVjQ4)

[![OIDS gameplay](http://img.youtube.com/vi/OrtrdDaKIQY/0.jpg)](https://www.youtube.com/embed/OrtrdDaKIQY)

As you can see, this ressemble to what we made before. You are a
little lander exploring a cave, and the gravity tends to let you crash
to the ground. But this time, there is also enemies shooting at you,
little mankinds that you should save by landing near them (not *on*
them), an armor for your lander, limited amount of fuel, fuel refiles,
teleporters, and much more. 

You are asked to implement something strongly inspired of this game,
but imagination and creativity are very welcome. For example, you
could make it so that the map is circular, with a little planet in the
center, and the gravity always moving you to that center (the
Cartesian coordinates that the engine requires are probably not very
adapted here).

Given the short time that you have to implement this project, you
should however try to keep modest and implement the features one after
the other. For example, I'm really unsure that a multiplayer mode is
possible at all on this game engine, so you probably want to implement
shooting and enemies before trying this. Try to always finish a
feature before starting the next one.

This is it! Go and have fun implementing your game!

On the path, try to learn from this experience. Try to think about the
algorithms that you are using in your game, and try to evaluate how
they behave in practice. Our game engine is not very powerful, so you
will probably have to optimize your code. For each problem that you
face, try to think about the possible alternatives, and how they would
compare. If unsure, you should strive to implement both and see which
one is more adapted.

Here are some problems that seem to be worth investigating. This list
is only indicative and in no way exclusive. There are many more
problems that could reveal interesting, while covering all presented
points is really much more than what is expected from you this week.

- The collision detection is one of the central problem in many games.
  I'm not sure that you have enough moving entities to mandate a
  complex solution such as Q-trees, but there is other approaches that
  you may want to try. The ground collision detection will also need
  improvements when you will add "islands" or concave spaces to your
  game.
  
- AI is the other big topic in games programming. How could the
  mankind avoid getting flattened by the lander while managing to get 
  rescued? How should the enemies behave to make the game challenging
  but doable? Could you implement several difficulty levels, maybe?
  Programming an automated player is certainly possible, but it sounds
  like a lot of work.
  
- Gameplay elements are also worth investigating, even if it's less
  algorithmic (and thus less related to such a programing project).
  What kind of enemy behavior could you implement? The ground may be
  windy, or it may be some radioactive areas or other? Or your bullets
  may partially destroy the cave, that could partially collapse if you
  shoot too much? Maybe you prefer RPG games where you are rewarded
  for the guys that you save, in order to buy bigger and better ships?
  Or you prefer RTS games, where your guys the mine ore that gets
  transformed into metal and then ships by specific plants? What if
  you take ship heat into account, forbidding to use the motor too
  often, regardless of the remaining fuel amount? 
  
As you can see, we could find enough extension ideas in that game to
occupate a few years at least. This is the good thing when you program:
there is always a nice thing that you could add to your pet project.
Only your imagination is limiting.

But your time until the project defense is rather limited, so you have
to choose what you want to implement. Be prepared to justify the
[algorithmic] choices that you do then ;)
