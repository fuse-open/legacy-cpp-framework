if (LINUX)
    return()
endif()

if (MSVC)
    add_definitions("/wd4013 /wd4267 /wd4996")
endif()

set(DIR ${PROJECT_SOURCE_DIR}/3rdparty/libjpeg)
file(STRINGS ${DIR}/CMakeLists.txt JPEG_VERSION_LINE REGEX "^set\\(VERSION [0-9]")
string(REGEX REPLACE "^set\\(VERSION ([0-9.]+)\\).*" "\\1" VERSION "${JPEG_VERSION_LINE}")
string(REPLACE "." ";" VERSION_PARTS "${VERSION}")
list(GET VERSION_PARTS 0 VERSION_MAJOR)
list(GET VERSION_PARTS 1 VERSION_MINOR)
list(GET VERSION_PARTS 2 VERSION_PATCH)
math(EXPR LIBJPEG_TURBO_VERSION_NUMBER
    "${VERSION_MAJOR} * 1000000 + ${VERSION_MINOR} * 1000 + ${VERSION_PATCH}")
set(JPEG_LIB_VERSION 62)
set(C_ARITH_CODING_SUPPORTED 1)
set(D_ARITH_CODING_SUPPORTED 1)
if (IOS OR OSX)
    set(SIZE_T 8)
else()
    include(CheckTypeSize)
    check_type_size("size_t" SIZE_T)
endif()
if (NOT SIZE_T)
    message(FATAL_ERROR "Could not determine the size of size_t for libjpeg")
endif()
set(BUILD "")
set(HIDDEN "")
set(SIMD_ARCHITECTURE NONE)
if (MSVC)
    set(INLINE __inline)
    set(THREAD_LOCAL "__declspec(thread)")
else()
    set(INLINE inline)
    set(THREAD_LOCAL __thread)
endif()
file(STRINGS ${DIR}/CMakeLists.txt JPEG_COPYRIGHT_LINE REGEX "^set\\(COPYRIGHT_YEAR ")
string(REGEX REPLACE "^set\\(COPYRIGHT_YEAR \"([^\"]+)\"\\).*" "\\1" COPYRIGHT_YEAR "${JPEG_COPYRIGHT_LINE}")
configure_file(${DIR}/src/jconfig.h.in ${CMAKE_CURRENT_BINARY_DIR}/jconfig.h)
configure_file(${DIR}/src/jconfigint.h.in ${CMAKE_CURRENT_BINARY_DIR}/jconfigint.h)
configure_file(${DIR}/src/jversion.h.in ${CMAKE_CURRENT_BINARY_DIR}/jversion.h)
file(GLOB HEADERS ${DIR}/src/*.h)
file(COPY ${HEADERS} DESTINATION ${PROJECT_SOURCE_DIR}/include)
file(COPY ${CMAKE_CURRENT_BINARY_DIR}/jconfig.h
    ${CMAKE_CURRENT_BINARY_DIR}/jconfigint.h
    ${CMAKE_CURRENT_BINARY_DIR}/jversion.h
    DESTINATION ${PROJECT_SOURCE_DIR}/include)
add_library(jpeg STATIC
    ${DIR}/src/jaricom.c
    ${DIR}/src/jcapimin.c
    ${DIR}/src/jcapistd.c
    ${DIR}/src/jcarith.c
    ${DIR}/src/jccoefct.c
    ${DIR}/src/jccolor.c
    ${DIR}/src/jcdctmgr.c
    ${DIR}/src/jchuff.c
    ${DIR}/src/jcinit.c
    ${DIR}/src/jcmainct.c
    ${DIR}/src/jcmarker.c
    ${DIR}/src/jcmaster.c
    ${DIR}/src/jcomapi.c
    ${DIR}/src/jcparam.c
    ${DIR}/src/jcprepct.c
    ${DIR}/src/jcsample.c
    ${DIR}/src/jctrans.c
    ${DIR}/src/jdapimin.c
    ${DIR}/src/jdapistd.c
    ${DIR}/src/jdarith.c
    ${DIR}/src/jdatadst.c
    ${DIR}/src/jdatasrc.c
    ${DIR}/src/jdcoefct.c
    ${DIR}/src/jdcolor.c
    ${DIR}/src/jddctmgr.c
    ${DIR}/src/jdhuff.c
    ${DIR}/src/jdinput.c
    ${DIR}/src/jdmainct.c
    ${DIR}/src/jdmarker.c
    ${DIR}/src/jdmaster.c
    ${DIR}/src/jdmerge.c
    ${DIR}/src/jdpostct.c
    ${DIR}/src/jdsample.c
    ${DIR}/src/jdtrans.c
    ${DIR}/src/jerror.c
    ${DIR}/src/jfdctflt.c
    ${DIR}/src/jfdctfst.c
    ${DIR}/src/jfdctint.c
    ${DIR}/src/jidctflt.c
    ${DIR}/src/jidctfst.c
    ${DIR}/src/jidctint.c
    ${DIR}/src/jmemmgr.c
    ${DIR}/src/jmemnobs.c
    ${DIR}/src/jquant1.c
    ${DIR}/src/jquant2.c
    ${DIR}/src/jutils.c)
target_include_directories(jpeg BEFORE PRIVATE ${CMAKE_CURRENT_BINARY_DIR})
