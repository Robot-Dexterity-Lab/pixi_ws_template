# pixi_ws_template

A reproducible **Pixi**-managed ROS2 workspace template. One `pixi.toml`,
two ready-to-use environments:

| Environment | Target Ubuntu | ROS2 distro | Python |
|-------------|---------------|-------------|--------|
| `humble`    | 22.04         | Humble      | 3.10   |
| `jazzy`     | 24.04         | Jazzy       | 3.12   |

Both ship with a baseline of common Python packages
(`numpy`, `scipy`, `matplotlib`, `pandas`, `opencv`, `jupyterlab`,
`pytest`, `black`, `ruff`, `rich`, `typer`, …) and the ROS2 desktop
metapackage plus `colcon` and `rosdep`.

Pixi pulls everything from conda-forge + RoboStack, so **you do not need
to install ROS2 system-wide** and the same workspace works on any
recent Linux host (or in a Docker container) regardless of the host's
Ubuntu version.

---

## 1. Prerequisites

Install pixi once per machine:

```bash
curl -fsSL https://pixi.sh/install.sh | bash
# then restart your shell or `source ~/.bashrc`
pixi --version
```

That is the only system-level dependency. No `apt install ros-*`
required.

---

## 2. Get the template

```bash
git clone <this-repo> my_ws        # or copy the folder
cd my_ws
```

---

## 3. Pick an environment and install

```bash
# Ubuntu 22.04 / ROS2 Humble:
pixi install -e humble

# Ubuntu 24.04 / ROS2 Jazzy:
pixi install -e jazzy
```

The first install downloads ~2 GB into `./.pixi/` and produces a
`pixi.lock` you should commit so collaborators get bit-identical
environments.

---

## 4. Drop into a shell

```bash
pixi shell -e humble        # or  -e jazzy
```

Inside the shell `ros2`, `colcon`, `rosdep`, `python`, and every
package listed in `pixi.toml` are on `PATH`. `ROS_DISTRO` and
`RMW_IMPLEMENTATION` are pre-set by the activation hook.

Quick check:

```bash
pixi run -e humble info
# ROS_DISTRO=humble
# Python 3.10.x
# /<...>/.pixi/envs/humble/bin/ros2
```

### Optional: a `pj` / `ph` shortcut

Typing `pixi shell -e jazzy` every time gets old. Add a shell alias so
you can drop into the env from any workspace with a single command:

```bash
# ~/.bashrc  (or ~/.zshrc)
alias pj='pixi shell -e jazzy'
alias ph='pixi shell -e humble'
```

Then `source ~/.bashrc` (or restart the terminal). From the root of any
pixi workspace:

```bash
cd my_ws
pj          # == pixi shell -e jazzy
ph          # == pixi shell -e humble
```

The alias resolves the env from the `pixi.toml` in the current
directory, so the same `pj` works across every pixi workspace you have.

---

## 5. Build your own ROS2 packages

Drop colcon packages under `src/` exactly as in a normal ROS2
workspace, then:

```bash
pixi run -e humble build         # colcon build --symlink-install
pixi run -e humble ros2-shell    # shell with install/setup.bash sourced
```

Inside the `ros2-shell` you can `ros2 run my_pkg my_node` as usual.

To wipe build artifacts:

```bash
pixi run clean
```

---

## 6. Smoke test

In two terminals:

```bash
pixi run -e humble demo-talker
```

```bash
pixi run -e humble demo-listener
```

You should see `Hello World: N` messages flowing.

---

## 7. Customizing the template

* **Add a Python package** → append it under `[dependencies]` in
  `pixi.toml`, then `pixi install`.
* **Add a ROS2 package** (e.g. `nav2`, `moveit2`) → append it under
  `[feature.<distro>.dependencies]` with the distro prefix, e.g.
  `ros-humble-nav2-bringup = "*"`. Browse available packages on
  <https://robostack.github.io/>.
* **Pin versions** → replace `"*"` with a constraint like `">=1.26,<2"`.
* **Add a new environment** (e.g. Iron, Rolling) → add a feature block
  pointing at `https://prefix.dev/robostack-<distro>` and a matching
  entry under `[environments]`.
* **Add a task** → see the `[tasks]` table in `pixi.toml`. Tasks are
  run with `pixi run -e <env> <task>`.

---

## 8. Updating

```bash
pixi update            # bumps lockfile within constraints
pixi update -e jazzy   # only one environment
```

Commit the updated `pixi.lock` so teammates get the same versions.

---

## 9. Project layout

```
.
├── pixi.toml          # workspace + environment definitions
├── pixi.lock          # exact resolved versions (commit this)
├── README.md
├── .gitignore
└── src/               # your colcon packages go here
```

---

## 10. Troubleshooting

* **`ros2: command not found`** — you forgot `-e <env>` or you are
  outside `pixi shell`. Pixi does not pollute the global shell.
* **Solver conflicts after editing `pixi.toml`** — delete
  `pixi.lock` and run `pixi install -e <env>` again.
* **DDS discovery doesn't work across machines** — the template uses
  `rmw_cyclonedds_cpp`. Make sure both peers run the same RMW and are
  on the same `ROS_DOMAIN_ID`.
* **GUI tools (rviz2, rqt) on Wayland** — set `QT_QPA_PLATFORM=xcb`
  before launching, or run from an X11 session.

---

## License

Template scaffolding is released under the MIT license. ROS2 and the
RoboStack packages retain their own upstream licenses.
