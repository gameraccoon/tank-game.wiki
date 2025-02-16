More and more things break over the years in the code that was compiling yesterday.
So I created this list of incidents related to compiler updates, OS updates, github action breakages, and similar things that make previously working builds fail without changing anything in the project (code, configs, scripts, resources, etc.).

* 2025-02-16 upload_artifact@v3 stopped working, requiring an update to v4.
  * Fix: change the version [done](https://github.com/gameraccoon/tank-game/commit/1737f38e4621b82fd7c3c26d9d641666de2feb44)
* on the Ubuntu version that actions are running SDL2_mixer can't link fluidsynth anymore.
  * Fix: investigation ongoing

