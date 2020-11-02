# use folder name as library name
get_filename_component(DIR_NAME ${CMAKE_CURRENT_SOURCE_DIR} NAME)
set(LIB_NAME "${PROJECT_SHORT_NAME}-${DIR_NAME}")

add_library(
    ${LIB_NAME} SHARED 
    ${CMAKE_CURRENT_SOURCE_DIR}/base.cxx 
    ${CMAKE_CURRENT_SOURCE_DIR}/linear.cxx
    ${CMAKE_CURRENT_SOURCE_DIR}/polynomial.cxx 
    ${CMAKE_CURRENT_SOURCE_DIR}/spline.cxx 
)
target_include_directories(${LIB_NAME} PUBLIC 
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_PREFIX}/include>
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
)
install(TARGETS ${LIB_NAME}
	DESTINATION lib
         EXPORT ${PROJECT_SHORT_NAME}-targets
)
install(
    FILES base.h linear.h polynomial.h spline.h  
    DESTINATION include/${PROJECT_NAME}/${DIR_NAME}
)