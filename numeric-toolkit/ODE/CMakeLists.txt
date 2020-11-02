# use folder name as library name
get_filename_component(DIR_NAME ${CMAKE_CURRENT_SOURCE_DIR} NAME)
set(LIB_NAME "${PROJECT_SHORT_NAME}-${DIR_NAME}")

add_library(${LIB_NAME} INTERFACE)
target_include_directories(${LIB_NAME} INTERFACE 
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_PREFIX}/include>
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
)
add_subdirectory(stepper)
install(TARGETS ${LIB_NAME}
	DESTINATION lib
         EXPORT ${PROJECT_SHORT_NAME}-targets
)
install(FILES types.h solver.h 
  DESTINATION include/${PROJECT_NAME}/${DIR_NAME}
)