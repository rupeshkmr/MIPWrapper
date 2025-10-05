add_library(MIPWrapper
    CoMISoWrapper.cpp
    CoMISoWrapper.h
)

target_include_directories(MIPWrapper PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/)
target_link_libraries(MIPWrapper CoMISo)
