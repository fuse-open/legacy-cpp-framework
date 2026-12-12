if (OSX)
    set(SDL_SHARED OFF CACHE BOOL "Build a shared version of the library")
    # Xcode try-compiles can fail during configuration and leave these
    # standard macOS headers incorrectly marked as unavailable in the cache.
    set(STDC_HEADERS 1)
    set(HAVE_STDINT_H 1)
    set(HAVE_STRING_H 1)
    set(HAVE_WCHAR_H 1)
    set(HAVE_GCC_ATOMICS 1)
    set(DIR ${PROJECT_SOURCE_DIR}/3rdparty/sdl2)
    add_subdirectory(${DIR} ${CMAKE_BINARY_DIR}/SDL2)

    file(GLOB SDL2_HEADERS ${DIR}/include/*.h)
    file(COPY ${SDL2_HEADERS} DESTINATION ${PROJECT_SOURCE_DIR}/include/SDL2)
endif()
