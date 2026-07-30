cmake_minimum_required(VERSION 3.8)
project(camera_traj)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
# uncomment the following section in order to fill in
# further dependencies manually.
# find_package(<dependency> REQUIRED)

configure_file(
  wrapper.sh.in
  ${CMAKE_CURRENT_BINARY_DIR}/camera_traj
  @ONLY
)

install(PROGRAMS ${CMAKE_CURRENT_BINARY_DIR}/camera_traj
  DESTINATION lib/${PROJECT_NAME})

install(DIRECTORY launch
        DESTINATION share/${PROJECT_NAME})

install(DIRECTORY config
        DESTINATION share/${PROJECT_NAME})

ament_package()