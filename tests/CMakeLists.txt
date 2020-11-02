add_executable(FDtest FDtest.cxx)
target_link_libraries(FDtest numtk-specfunc)

add_executable(bessel bessel_test.cxx)
target_link_libraries(bessel numtk-specfunc)

add_executable(Yfunction Yfunction.cxx)
target_link_libraries(Yfunction numtk-specfunc)

add_executable(ODE_PD5test ODE_PD5test.cxx)
target_link_libraries(ODE_PD5test numtk-ODE)

add_executable(ODE_PD853test ODE_PD853test.cxx)
target_link_libraries(ODE_PD853test numtk-ODE)

install(TARGETS FDtest
                bessel
			    Yfunction
			    ODE_PD5test
			    ODE_PD853test
	    DESTINATION tests
)
