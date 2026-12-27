# Baxter/Sawyer Workstation for Windows

A Docker-based development workstation for Rethink Robotics Baxter and Sawyer
robots on Windows. Baxter's SDK targets ROS 1 Indigo (Ubuntu 14.04), which is
hard to install on current machines and does not run on Windows. This repo
puts that ROS 1 stack in a container next to a ROS 2 Humble + MoveIt 2
container, managed with Docker Compose and Windows batch scripts. It is meant
to avoid a Linux dual-boot or VM.

I built this in summer 2025 during my research assistantship with Dr. Kevin
Wedeward at Fort Lewis College, where I revived two Rethink robots (Sawyer and
Baxter) and set up their ROS 1 / ROS 2 development environment.

![Two red robots in a lab: Sawyer in front with its arm raised, and the two-armed Baxter behind it](docs/media/sawyer_and_baxter.jpg)

*Sawyer in front, Baxter behind. The photo does not show this container setup in use.*

**Status.** The ROS 1 container with the Baxter SDK is meant to control the
robot. In a test with a stand-in for the robot it could read topics and call
services, but the commands it publishes, including enable and disable, did not
arrive. The ROS 1 to ROS 2 bridge is not finished.
[Known limitations](#known-limitations) covers both. Sawyer is covered only by
reference commands in
[`docs/sawyer_simulation_commands.md`](docs/sawyer_simulation_commands.md); the
containers do not include the Intera SDK.

## Architecture

```
+----------------------------------------------------------------------+
|                     Windows host (Docker Desktop)                     |
|                                                                       |
|  +-----------------------+          +----------------------------+   |
|  | baxter_ros1_container |          | moveit_ros2_container      |   |
|  | ROS 1 Indigo          |          | ROS 2 Humble               |   |
|  | Baxter SDK + examples |          | MoveIt 2, RViz 2           |   |
|  +-----------+-----------+          | ros1_bridge (source)       |   |
|              |                      +--------------+-------------+   |
|              |                                     |                 |
|              |        +----------------------+     |                 |
|              +--------| ros_bridge_container |-----+                 |
|              |        | ROS 1 <-> ROS 2      |                       |
|              |        +----------------------+                       |
|              |                                                       |
|              |          shared_ws/ mounted at /shared_ws             |
+--------------+-------------------------------------------------------+
               |
               |  Ethernet (ROS_MASTER_URI=http://192.168.42.2:11311)
               v
     Baxter / Sawyer robot (runs the ROS 1 master on board)
```

- **`baxter_ros1_container`** (`baxter_ros1/Dockerfile`) — ROS 1 Indigo with
  the Rethink Robotics SDK (`baxter`, `baxter_interface`, `baxter_tools`,
  `baxter_common`, `baxter_examples`) cloned and built in a catkin workspace
  at `/ros/ws_baxter`. `ROS_MASTER_URI` points at the robot, which runs the
  ROS master on its on-board computer. With this setup its
  commands do not reach the robot; see [Known limitations](#known-limitations).
- **`ros_bridge_container`** (`bridge/Dockerfile`) — an Ubuntu 18.04
  environment with ROS 1 Melodic message packages and build tools, intended
  for building `ros1_bridge` so ROS 2 nodes can exchange topics with the
  ROS 1 robot. Not finished; see [Known limitations](#known-limitations).
- **`moveit_ros2_container`** (`moveit_ros2/Dockerfile`) — ROS 2 Humble with
  MoveIt 2, `ros2_control`, RViz 2, and the `ros1_bridge` source in a colcon
  workspace at `/ros/ws_moveit2`. Used for motion planning and new ROS 2
  development.
- **`shared_ws/`** — mounted at `/shared_ws` in the ROS 1 and MoveIt
  containers, so scripts written on the Windows host are immediately
  available inside both.

## Repository layout

```
baxter_ros1/        Dockerfile for the ROS 1 Indigo + Baxter SDK container
bridge/             Dockerfile for the ROS 1 <-> ROS 2 bridge container
moveit_ros2/        Dockerfile for the ROS 2 Humble + MoveIt 2 container
shared_ws/          Host-mounted workspace (example: simple_baxter_control.py)
docs/               ROS 2 startup notes and Sawyer simulation commands
docker-compose.yml  Orchestrates the three containers
setup.bat           Checks Docker, builds and starts everything
test_baxter.bat     Enables the robot and runs a short movement test
start_moveit.bat    Enables the robot and opens a MoveIt container shell
stop_all.bat        Stops all containers
```

## Prerequisites

- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)
  with Linux containers enabled
- [Git for Windows](https://git-scm.com/download/win)
- A network connection to the robot (default IP `192.168.42.2`)
- Optional, for GUI tools such as RViz 2: an X server on the host
  (e.g. [VcXsrv](https://sourceforge.net/projects/vcxsrv/))

## Quick start

```bat
git clone https://github.com/Janga786/Baxter-Sawyer_Work_Station_Windows.git
cd Baxter-Sawyer_Work_Station_Windows
setup.bat
```

`setup.bat` verifies Docker is installed and running, then runs
`docker-compose build` (expect 15–20 minutes on the first build) and
`docker-compose up -d`, and prints the most common robot commands.

`setup.bat` sets `BAXTER_IP=192.168.42.2`. If your robot uses a different
address, edit that line in `setup.bat`, or set `BAXTER_IP` yourself and run
the manual commands instead:

```bat
set BAXTER_IP=<your-robot-ip>
docker-compose build
docker-compose up -d
docker-compose ps
```

## Usage

The commands below that enable, move or disable the robot need a network setup
that this repository does not have yet. See
[Known limitations](#known-limitations).

Enable the robot (required before any movement):

```bat
docker exec -it baxter_ros1_container bash -c "source /opt/ros/indigo/setup.bash && source /ros/ws_baxter/devel/setup.bash && rosrun baxter_tools enable_robot.py -e"
```

Run a quick movement test (or use `test_baxter.bat`, which does both steps):

```bat
docker exec -it baxter_ros1_container bash -c "source /opt/ros/indigo/setup.bash && source /ros/ws_baxter/devel/setup.bash && rosrun baxter_examples joint_velocity_wobbler.py"
```

Run the included example script (a joint-position wave demo using the Baxter
SDK, from the shared workspace). **The script enables the robot and never
disables it.** Run the disable command below when it ends, and also if it stops
early. It has not been run on a robot in its current form (see
[Known limitations](#known-limitations)):

```bat
docker exec -it baxter_ros1_container bash -c "source /opt/ros/indigo/setup.bash && source /ros/ws_baxter/devel/setup.bash && python /shared_ws/simple_baxter_control.py"
```

Open a ROS 2 / MoveIt shell (or use `start_moveit.bat`, which also enables
the robot first):

```bat
docker exec -it moveit_ros2_container bash -c "cd /shared_ws && source /opt/ros/humble/setup.bash && bash"
```

Disable the robot:

```bat
docker exec -it baxter_ros1_container bash -c "source /opt/ros/indigo/setup.bash && source /ros/ws_baxter/devel/setup.bash && rosrun baxter_tools enable_robot.py -d"
```

Stop everything (or use `stop_all.bat`):

```bat
docker-compose down
```

For ROS 2 workflow notes and Sawyer (Intera SDK) simulation commands, see
[`docs/ros2_startup.md`](docs/ros2_startup.md) and
[`docs/sawyer_simulation_commands.md`](docs/sawyer_simulation_commands.md).

## Known limitations

- **The wave script is not tested on the robot.** Until December 2026,
  `shared_ws/simple_baxter_control.py` called `Limb.set_joint_position`, a
  method the Baxter SDK does not have. It would have moved the right arm to the
  wave pose, stopped with an error, and left the robot enabled. The wave now
  uses `move_to_joint_positions`, the call the script already used for its
  first move. This was checked only against a small program that stands in for
  the robot. The script still leaves the robot enabled when it ends.
- **The ROS 1 to ROS 2 bridge is not working yet.** Building `ros1_bridge`
  needs a ROS 1 and a ROS 2 install sourced in the same shell. The bridge
  container (Ubuntu 18.04) has ROS 1 Melodic message packages and build
  tools but no ROS 2 install, and its `/start_bridge.sh` sources Noetic and
  Humble paths that are not present. The MoveIt container carries the
  `ros1_bridge` source. Neither container has both installs, so the
  bridge cannot be built as committed.
- **Commands published from the container do not reach the robot.** In ROS 1 the
  receiver connects back to the publisher. `docker-compose.yml` sets no
  `ROS_IP`, so the container announces itself under a name that the robot cannot
  look up. Enabling, disabling and every joint command are published topics. This
  was checked with two Linux containers, one standing in for the robot. Reading a
  topic and calling a service worked, but a published message and
  `enable_robot.py -e` did not arrive. Both worked once `ROS_IP` was set to an
  address the other container could reach. Behind Docker Desktop the robot also
  needs a network path back into the container. That part is not solved here, and
  none of this was tested on Windows or on a robot.
- **GUI tools need an X server.** RViz 2 and other Qt tools in the MoveIt
  container render through `DISPLAY` (default `host.docker.internal:0.0`),
  which requires an X server such as VcXsrv running on Windows.

## Troubleshooting

- **Docker is not running** — start Docker Desktop before running
  `setup.bat` or any `docker-compose` command, and make sure Linux
  containers are enabled.
- **Build fails** — re-run `docker-compose build`; the ROS 1 Indigo base
  image and Rethink repositories are old, so transient network errors during
  the first build are the most common cause.
- **Robot does not enable** — confirm the robot is powered on and reachable
  (`ping 192.168.42.2` from the host), and that `BAXTER_IP` /
  `ROS_MASTER_URI` match your robot's actual address. If they do, see the network
  item under [Known limitations](#known-limitations).
- **Container exits immediately** — check logs with
  `docker-compose logs <service>`; `docker-compose ps` shows the state of
  all three services.

## License

MIT. See [LICENSE](LICENSE).
