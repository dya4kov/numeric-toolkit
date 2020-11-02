set(FERMI_DIRAC_SRC
  ${CMAKE_CURRENT_SOURCE_DIR}/complete/DMHalf.cxx 
  ${CMAKE_CURRENT_SOURCE_DIR}/complete/MHalf.cxx 
  ${CMAKE_CURRENT_SOURCE_DIR}/complete/Half.cxx 
  ${CMAKE_CURRENT_SOURCE_DIR}/complete/ThreeHalf.cxx
  ${CMAKE_CURRENT_SOURCE_DIR}/incomplete/HalfInc.cxx
  ${CMAKE_CURRENT_SOURCE_DIR}/incomplete/ThreeHalfInc.cxx
  ${CMAKE_CURRENT_SOURCE_DIR}/Yfunction/Yfunction.cxx
    PARENT_SCOPE
)
add_subdirectory(Yfunction)
install(
    FILES complete.h incomplete.h Yfunction.h
    DESTINATION include/${PROJECT_NAME}/${DIR_NAME}/fermi-dirac
)