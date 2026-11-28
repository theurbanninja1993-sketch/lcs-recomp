# Grand Theft Auto: Liberty City Stories — recompiled for PC

**Downloads: see [Releases](../../releases).** Each release is the port's source
plus a small build driver (`ps2x_build`). There is **no game data and no
generated code** in it: the game is compiled on your machine from your own copy
of the disc.

- **Windows:** `LCS-Recomp-v*-Windows-x64.zip`
- **Linux:** `LCS-Recomp-v*-Linux-x64.tar.gz`

## Using a release

With [RecompLauncher](https://recomplauncher.com/), add the unzipped folder as a
game: it asks for your disc image, runs the setup step ("Building the game from
your disc") and then Play starts it.

By hand, that same step is:

```sh
./ps2x_build --prepare --game "/path/to/your/disc.iso" --id lcs
./src/build/ps2xRuntime/ps2EntryRunner "/path/to/your/disc/SLUS_214.23"
```

On Windows the first build fetches its compiler, CMake and Ninja (about 200 MB)
into `toolchains/`; on Linux it uses the system `cmake`, `ninja` and C++ compiler.

## You need

Your own USA copy of *Liberty City Stories* (SLUS-214.23). A `.chd` is not read
directly: convert it first with `chdman extractdvd -i game.chd -o game.iso`.
The ISO is only needed during the build.

## Legal

*Grand Theft Auto: Liberty City Stories* is © Rockstar Games / Take-Two
Interactive. This project is not affiliated with or endorsed by them. It
distributes no game code and no game data; everything derived from the game is
made on your own machine from your own copy.

## Built with AI

The port was written with coding assistants under human direction, and every
change was built and run before it was kept. Said plainly, and early, because
some people would rather not use software made this way.

AI was also used for one piece of artwork: the Custom Soundtracks logo on the
radio wheel (`games/lcs/custom_logo.png` in the combined repo) was generated
with Google Gemini, then cut out and resized for the wheel. Replace that file
beside the game to use a different logo.
