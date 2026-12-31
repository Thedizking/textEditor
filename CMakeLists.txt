cmake_minimum_required(VERSION 3.16)

project(textEditor LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(SDL2 CONFIG QUIET)
find_package(SDL2_ttf CONFIG QUIET)

if(TARGET SDL2::SDL2 AND TARGET SDL2_ttf::SDL2_ttf)
    set(TEXTEDITOR_SDL_TARGET SDL2::SDL2)
    set(TEXTEDITOR_SDLMAIN_TARGET SDL2::SDL2main)
    set(TEXTEDITOR_TTF_TARGET SDL2_ttf::SDL2_ttf)
elseif(UNIX)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(SDL2 REQUIRED IMPORTED_TARGET sdl2)
    pkg_check_modules(SDL2_TTF REQUIRED IMPORTED_TARGET SDL2_ttf)
    set(TEXTEDITOR_SDL_TARGET PkgConfig::SDL2)
    set(TEXTEDITOR_TTF_TARGET PkgConfig::SDL2_TTF)
else()
    message(FATAL_ERROR
        "SDL2 and SDL2_ttf were not found. On Windows, install them with vcpkg:\n"
        "  vcpkg install sdl2 sdl2-ttf --triplet x64-windows\n"
        "Then configure with:\n"
        "  cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=<vcpkg-root>/scripts/buildsystems/vcpkg.cmake"
    )
endif()

add_executable(textEditor main.cpp)

target_link_libraries(textEditor PRIVATE
    ${TEXTEDITOR_SDL_TARGET}
    ${TEXTEDITOR_TTF_TARGET}
)

if(TARGET ${TEXTEDITOR_SDLMAIN_TARGET})
    target_link_libraries(textEditor PRIVATE ${TEXTEDITOR_SDLMAIN_TARGET})
endif()

add_custom_command(TARGET textEditor POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${CMAKE_CURRENT_SOURCE_DIR}/Fonts"
        "$<TARGET_FILE_DIR:textEditor>/Fonts"
)
