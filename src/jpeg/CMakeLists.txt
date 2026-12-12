if (LINUX)
    return()
endif()

if (MSVC)
    add_definitions("/wd4013 /wd4267 /wd4996")
endif()

set(JPEG_ROOT ${PROJECT_SOURCE_DIR}/3rdparty/libjpeg)
set(DIR ${JPEG_ROOT}/src)
file(STRINGS ${JPEG_ROOT}/CMakeLists.txt JPEG_VERSION_LINE REGEX "^set\\(VERSION [0-9]")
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
file(STRINGS ${JPEG_ROOT}/CMakeLists.txt JPEG_COPYRIGHT_LINE REGEX "^set\\(COPYRIGHT_YEAR ")
string(REGEX REPLACE "^set\\(COPYRIGHT_YEAR \"([^\"]+)\"\\).*" "\\1" COPYRIGHT_YEAR "${JPEG_COPYRIGHT_LINE}")
configure_file(${DIR}/jconfig.h.in ${CMAKE_CURRENT_BINARY_DIR}/jconfig.h)
configure_file(${DIR}/jconfigint.h.in ${CMAKE_CURRENT_BINARY_DIR}/jconfigint.h)
configure_file(${DIR}/jversion.h.in ${CMAKE_CURRENT_BINARY_DIR}/jversion.h)
file(GLOB HEADERS ${DIR}/*.h)
file(COPY ${HEADERS} DESTINATION ${PROJECT_SOURCE_DIR}/include)
file(COPY ${CMAKE_CURRENT_BINARY_DIR}/jconfig.h
    ${CMAKE_CURRENT_BINARY_DIR}/jconfigint.h
    ${CMAKE_CURRENT_BINARY_DIR}/jversion.h
    DESTINATION ${PROJECT_SOURCE_DIR}/include)
add_library(jpeg STATIC
    ${DIR}/jcapimin.c
    ${DIR}/wrapper/jcapistd-8.c
    ${DIR}/wrapper/jcapistd-12.c
    ${DIR}/wrapper/jcapistd-16.c
    ${DIR}/wrapper/jccoefct-8.c
    ${DIR}/wrapper/jccoefct-12.c
    ${DIR}/wrapper/jccolor-8.c
    ${DIR}/wrapper/jccolor-12.c
    ${DIR}/wrapper/jccolor-16.c
    ${DIR}/wrapper/jcdctmgr-8.c
    ${DIR}/wrapper/jcdctmgr-12.c
    ${DIR}/wrapper/jcdiffct-8.c
    ${DIR}/wrapper/jcdiffct-12.c
    ${DIR}/wrapper/jcdiffct-16.c
    ${DIR}/jchuff.c
    ${DIR}/jcicc.c
    ${DIR}/jcinit.c
    ${DIR}/jclhuff.c
    ${DIR}/wrapper/jclossls-8.c
    ${DIR}/wrapper/jclossls-12.c
    ${DIR}/wrapper/jclossls-16.c
    ${DIR}/wrapper/jcmainct-8.c
    ${DIR}/wrapper/jcmainct-12.c
    ${DIR}/wrapper/jcmainct-16.c
    ${DIR}/jcmarker.c
    ${DIR}/jcmaster.c
    ${DIR}/jcomapi.c
    ${DIR}/jcparam.c
    ${DIR}/jcphuff.c
    ${DIR}/wrapper/jcprepct-8.c
    ${DIR}/wrapper/jcprepct-12.c
    ${DIR}/wrapper/jcprepct-16.c
    ${DIR}/wrapper/jcsample-8.c
    ${DIR}/wrapper/jcsample-12.c
    ${DIR}/wrapper/jcsample-16.c
    ${DIR}/jctrans.c
    ${DIR}/jdapimin.c
    ${DIR}/wrapper/jdapistd-8.c
    ${DIR}/wrapper/jdapistd-12.c
    ${DIR}/wrapper/jdapistd-16.c
    ${DIR}/jdatadst.c
    ${DIR}/jdatasrc.c
    ${DIR}/wrapper/jdcoefct-8.c
    ${DIR}/wrapper/jdcoefct-12.c
    ${DIR}/wrapper/jdcolor-8.c
    ${DIR}/wrapper/jdcolor-12.c
    ${DIR}/wrapper/jdcolor-16.c
    ${DIR}/wrapper/jddctmgr-8.c
    ${DIR}/wrapper/jddctmgr-12.c
    ${DIR}/wrapper/jddiffct-8.c
    ${DIR}/wrapper/jddiffct-12.c
    ${DIR}/wrapper/jddiffct-16.c
    ${DIR}/jdhuff.c
    ${DIR}/jdicc.c
    ${DIR}/jdinput.c
    ${DIR}/jdlhuff.c
    ${DIR}/wrapper/jdlossls-8.c
    ${DIR}/wrapper/jdlossls-12.c
    ${DIR}/wrapper/jdlossls-16.c
    ${DIR}/wrapper/jdmainct-8.c
    ${DIR}/wrapper/jdmainct-12.c
    ${DIR}/wrapper/jdmainct-16.c
    ${DIR}/jdmarker.c
    ${DIR}/jdmaster.c
    ${DIR}/wrapper/jdmerge-8.c
    ${DIR}/wrapper/jdmerge-12.c
    ${DIR}/jdphuff.c
    ${DIR}/wrapper/jdpostct-8.c
    ${DIR}/wrapper/jdpostct-12.c
    ${DIR}/wrapper/jdpostct-16.c
    ${DIR}/wrapper/jdsample-8.c
    ${DIR}/wrapper/jdsample-12.c
    ${DIR}/wrapper/jdsample-16.c
    ${DIR}/jdtrans.c
    ${DIR}/jerror.c
    ${DIR}/jfdctflt.c
    ${DIR}/wrapper/jfdctfst-8.c
    ${DIR}/wrapper/jfdctfst-12.c
    ${DIR}/wrapper/jfdctint-8.c
    ${DIR}/wrapper/jfdctint-12.c
    ${DIR}/wrapper/jidctflt-8.c
    ${DIR}/wrapper/jidctflt-12.c
    ${DIR}/wrapper/jidctfst-8.c
    ${DIR}/wrapper/jidctfst-12.c
    ${DIR}/wrapper/jidctint-8.c
    ${DIR}/wrapper/jidctint-12.c
    ${DIR}/wrapper/jidctred-8.c
    ${DIR}/wrapper/jidctred-12.c
    ${DIR}/jmemmgr.c
    ${DIR}/jmemnobs.c
    ${DIR}/jpeg_nbits.c
    ${DIR}/wrapper/jquant1-8.c
    ${DIR}/wrapper/jquant1-12.c
    ${DIR}/wrapper/jquant2-8.c
    ${DIR}/wrapper/jquant2-12.c
    ${DIR}/wrapper/jutils-8.c
    ${DIR}/wrapper/jutils-12.c
    ${DIR}/wrapper/jutils-16.c
    ${DIR}/jaricom.c
    ${DIR}/jcarith.c
    ${DIR}/jdarith.c)
target_include_directories(jpeg BEFORE PRIVATE ${CMAKE_CURRENT_BINARY_DIR})
