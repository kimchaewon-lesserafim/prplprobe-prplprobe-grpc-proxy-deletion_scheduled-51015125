find_package(Protobuf CONFIG)
if (NOT Protobuf_FOUND)
  find_package(Protobuf REQUIRED)
endif()
find_package(gRPC CONFIG REQUIRED)

set(AMX_LDFLAGS
    amxc
    amxd
    amxp
    amxrt
    )

set(SOURCES
    proxy.cc
    utils.cc
    )

source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR} FILES ${SOURCES})

# For test target we need to link tr181_grpc_proxy objects extect main function because it would be run.
# To avoid that undesired behaviour, we create an object lib (proxy_obj) which is linked with both tr181_grpc_proxy and test_tr181_grpc_proxy executables.
# tr181_grpc_proxy will add main.cc in addition to SOURCES files to add main function.
add_library(proxy_obj OBJECT ${SOURCES})
target_include_directories(proxy_obj PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/../include)
target_link_libraries(proxy_obj PUBLIC protobuf::libprotobuf gRPC::grpc++ sahtrace prplprobe ${AMX_LDFLAGS})
