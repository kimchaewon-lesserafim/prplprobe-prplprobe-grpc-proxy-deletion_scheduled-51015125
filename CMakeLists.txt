cmake_minimum_required(VERSION 3.14)
project(prplprobe-grpc-proxy VERSION 0.1)

set(CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")
# set(CMAKE_CXX_STANDARD 14)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -ggdb3 -Wall -Wextra -Werror")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -DSAHTRACES_ENABLED -DSAHTRACES_LEVEL=500")

if(STAGINGDIR)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -I${STAGINGDIR}/include -L${STAGINGDIR}/lib -I${STAGINGDIR}/usr/include -L${STAGINGDIR}/usr/lib")
endif()

# hardening
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wformat -Werror=format-security -fstack-protector-strong -fPIE")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -Wl,-z,relro -fPIE -pie -lz")

if(COVERAGE)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-arcs -ftest-coverage")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -fprofile-arcs -ftest-coverage")
endif()

# src

add_subdirectory(src)

# executable

add_executable(prplprobe-grpc-proxy src/main.cc)
target_include_directories(prplprobe-grpc-proxy PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)
set_target_properties(prplprobe-grpc-proxy PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(prplprobe-grpc-proxy PRIVATE proxy_obj)

install(TARGETS prplprobe-grpc-proxy RUNTIME DESTINATION "usr/lib/prplprobe/collectors")

# test
if(COVERAGE)
    set(SRCDIR ${CMAKE_CURRENT_SOURCE_DIR}/src)
    add_subdirectory(test)
endif()

# doc
if(GEN_DOC)
    add_subdirectory(doc)
endif()
