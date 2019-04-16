Welcome to the bitol wiki!

# Setup

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Core/Copter
- ~/workshop/core/copter

```sh
$ docker build -t user/core-copter -f Dockerfile.copter .
```

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Core/DroneKit
- ~/workshop/core/dronekit

```sh
$ docker build -t user/core-dronekit -f Dockerfile.dronekit .
```

- ~/bitol/SoftwareDevelopmentEnvironment/Docker/Tasks/Id
- ~/workshop/task/id

```sh
$ docker build -t user/task-id -f Dockerfile.id .
```

# Run

```sh
user@xunankab:~/bitol/VirtualDroneSolution/UseCases/XunanKab$ bash Vehicle.sh -i powerup -s 172.17.0.1 -n quintanaroo -m 2 -g 15552
```

```sh
user@xunankab:~/bitol/VirtualDroneSolution/UseCases/XunanKab$ docker run user/task-id tcp:138.197.220.104:6762 1
```

- QGroundControl: 138.197.220.104:6762

ToDo

- Fix the allocation of ports in Vehicle
- https://app.gitbook.com/@theiotlearninginitiative/s/bitol/virtual-drone-solution/uses-cases/tasks