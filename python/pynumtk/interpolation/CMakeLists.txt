set(MODULE_NAME "_${PY_PROJECT_NAME}Interpolation")
pybind11_add_module(${MODULE_NAME} ${MODULE_NAME}.cxx)
target_link_libraries(${MODULE_NAME} PUBLIC ${PROJECT_SHORT_NAME}-interpolation)

install(TARGETS ${MODULE_NAME}
        DESTINATION python/${PY_PROJECT_NAME}/interpolation
)
install (FILES __init__.py DESTINATION python/${PY_PROJECT_NAME}/interpolation)
