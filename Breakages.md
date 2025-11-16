More and more things break over the years in the code that compiled fine just yesterday.

So much time got wasted on it that I decided to create this list of incidents related to compiler updates, OS updates, github action breakages, and similar things that make previously working builds fail without changing anything in the project itself. These things break git-bisect and make it very difficult to build any old version of the game.

* 2025-02-16 upload_artifact@v3 stopped working, requiring an update to v4.
  * Fix: change the version [done](https://github.com/gameraccoon/tank-game/commit/1737f38e4621b82fd7c3c26d9d641666de2feb44)
* 2025-02-16 on the Ubuntu version that actions are running SDL2_mixer can't link with fluidsynth anymore.
  * Fix: apparently something changed in Ubuntu and lib-fluidsynth is not enough for linking, full fluidsynth needs to be installed. A [fix](https://github.com/gameraccoon/tank-game/commit/bac32a201a8c405045bbb7b734891cbdb88e6a73) is applied only for the project, github action of SDL_mixer would need to be patched as well
* 2025-02-17 not really a breakage but the game started compiling on clang on github actions again, enabling it as part of normal CI.
  * clang on github actions previously couldn't find <format> include, even though the same clang version on my computer could. Now it seem to be fixed all of a sudden, but it also may be due to me enabling ccache
* 2025-11-16 Emscripten stopped compiling with a new warning `'__COUNTER__' is a C2y extension`.
  * Could not find how to suppress the warning, so [fix it](https://github.com/gameraccoon/simple-game-engine/commit/d6d084894ea62dbcb8d5595094569f950fbee85e) by replacing `__COUNTER__` with `__LINE__` as in these specific cases the potential conflicts of `__LINE__` don't matter.