# 12/05/2026 Update - Archiving the Repo

I've taken the difficult decison to archive this repo. This decision may not come as a surprise, as I haven't pushed a single commit since February - despite having many awesome people contributing with pull requests.

CTE had started as an experiment: after years researching the game, [Niko1point0](https://github.com/niko1point0) managed to manually craft a [custom level](https://www.youtube.com/watch?v=oG7dzsutGbg) on his own. That was a quite impressive feat, considering that only a subset of the level file was documented, yet enough was known to build complete levels for time trial gameplay. That simple level was a result of years of collaborative work from a project that wished to - one day - make CTR fully moddable.

Niko's method left me wondering whether it could be generalized and improved: could we convert a generic 3D file made in Blender to a playable CTR level? And the answer to that question is, well, this repo. Since its inception, CTE has managed to bring a community of people together: people who dreamt of making custom tracks for their childhood game, and people who wanted to contribute to the game research, so more features could be implemented in the editor. I'm grateful that CTE was the bridge that brought a community of people together, and I consider that to be the greatest achievement of this project.

CTE was always a community project. I myself never have made a single custom level for CTR. I never managed to get the first prototype running on my own. I was surrounded by talented people - coders, researchers and artists - who gathered together and helped making it all possible. I miss the countless hours researching the game, being in discord calls sharing what we've found, planning the next steps, reviewing code, discussing software architecture, testing the results. Maintaining this repo used to be a blast. Keyword: used to.

With the advancements of A.I and Large Language Models, my feelings toward modding games have deeply changed. Don't worry, I will not bore you with my personal opinion on A.I and its ethical problems, I'd rather focus on practical consequences. Since december 2025, I've been using LLMs myself in a daily basis for both professional work and personal projects. In my free time, I've toyed around with porting a few PSX games to PC, asking A.I to reverse engineer file formats and coming up with editors of their own... and unfortunately, I can say that modding games have become fairly trivial. Don't get me wrong: this is a golden age for game modding. PC ports, decomps, recomps, editors, reverse engineering, all of this have been trivialized by A.I. This should be a win for anyone who loves modding games. What I came to realize is: I don't like modding games. I've been treating reverse engineering as a puzzle, much like CTFs I've participated. I enjoyed the thrill of not knowing what I was getting into, spending hours stuck trying to make sense of disassembly in Ghidra, talking to people and trying to solve problems together. Handing over puzzle answers to a problem solver is one sure way to kill their joy.

I'm moving on from reverse engineering as a hobby. I'd like to thank everyone involved in the journey, I highly appreciate each contribution and each interaction I've had with multiple people in this community. As for the future of CTR custom tracks, [Blounard](https://github.com/Blounard/CrashTeamEditor) has actively maintained his own fork with features I never imagined CTE would one day have. I highly recommend anyone to check it out.

Farewell.

# CrashTeamEditor
Track editor for the Playstation 1 game Crash Team Racing

## Building

### Windows (Visual Studio)

1. Clone and fetch submodules (pybind11, glfw, etc.):
   - `git submodule update --init --recursive`
2. Install Python (the editor embeds Python via pybind11) and set `PYTHON_HOME` to your Python install root (the folder that contains `include/` and `libs/`).
   - Example: `PYTHON_HOME=C:\Users\you\AppData\Local\Programs\Python\Python312`
3. (Optional, for smaller bundles) Download the official Python embeddable ZIP and set `PYTHON_EMBED_HOME` to its extracted folder.
   - Example: `PYTHON_EMBED_HOME=C:\Users\you\Downloads\python-3.12.4-embed-amd64`
4. Open `CrashTeamEditor.sln` and build `x64` `Debug`/`Release`.
5. If the executable fails to start due to a missing `python3xx.dll`, add these to your debugger environment `PATH` (or system `PATH`):
   - `$(PYTHON_HOME)`
   - `$(PYTHON_HOME)\DLLs`

### Makefile (Linux/macOS/MSYS2)

- `make release` (or `make debug`)
- The Makefile uses `PYTHON_EXECUTABLE` (default: `python`) to detect include/lib paths via `sysconfig`.

## Python bindings

Bindings are implemented with pybind11 (included under `third_party/pybind11`). The same `python_bindings/cte_bindings.cpp` file exposes a standalone `crashteameditor` module and also registers an embedded module that the editor's built-in Python console reuses.

### Python API reference

See `docs/python_bindings.md` for the full list of exposed classes, methods, enums, and constants.

### Building CrashTeamEditor with Python support

Because the editor links `python_bindings/cte_bindings.cpp` directly, the build needs access to Python headers and libraries. See the `Building` section above for platform-specific setup (especially `PYTHON_HOME` on Windows).

### Standalone crashteameditor module

1. Configure the bindings build alongside the existing sources:
   ```sh
   cmake -S python_bindings -B python_bindings/build
   ```
   You may need to set `PYTHON_EXECUTABLE` if the default interpreter is not the one you intend to use.
2. Compile the module:
   ```sh
   cmake --build python_bindings/build --config Release
   ```
3. Import the generated `crashteameditor` module from Python scripts in the same interpreter whose headers were used during the build.
