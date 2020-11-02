find_package(GSL REQUIRED)
add_library(${PROJECT_SHORT_NAME}-libs INTERFACE)

add_subdirectory(interpolation)
target_link_libraries(${PROJECT_SHORT_NAME}-libs INTERFACE ${PROJECT_SHORT_NAME}-interpolation)

add_subdirectory(specfunc)
target_link_libraries(${PROJECT_SHORT_NAME}-libs INTERFACE ${PROJECT_SHORT_NAME}-specfunc)

add_subdirectory(ODE)
target_link_libraries(${PROJECT_SHORT_NAME}-libs INTERFACE ${PROJECT_SHORT_NAME}-ode)


install(TARGETS ${PROJECT_SHORT_NAME}-libs
         EXPORT ${PROJECT_SHORT_NAME}-targets
)
install(EXPORT ${PROJECT_SHORT_NAME}-targets DESTINATION share/cmake/${PROJECT_SHORT_NAME})