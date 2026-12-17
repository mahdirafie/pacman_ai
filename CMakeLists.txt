
cmake_minimum_required(VERSION 3.12)
project(Pacman)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(SOURCES
    src/main.cpp
    src/tile.cpp
    src/map.cpp
    src/wall.cpp
    src/pacman.cpp
    src/ghost.cpp
    src/blinky.cpp
    src/pinky.cpp
    src/inky.cpp
    src/clyde.cpp
    src/chase.cpp
    src/scatter.cpp
    src/eaten.cpp
    src/timer.cpp
    src/pellet.cpp
    src/frightened.cpp
    src/animation.cpp
    src/menu.cpp
    src/Game.cpp
    src/fruit.cpp
)

add_executable(exe ${SOURCES})

target_include_directories(exe PRIVATE
    header
    /opt/sfml2/include
)

target_link_directories(exe PRIVATE
    /opt/sfml2/lib
)

target_link_libraries(exe PRIVATE
    sfml-graphics
    sfml-window
    sfml-audio
    sfml-system
)

set_target_properties(exe PROPERTIES
    BUILD_RPATH "/opt/sfml2/lib"
)

