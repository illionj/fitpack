cmake_minimum_required(VERSION 3.14)
project(fitpack_fortran LANGUAGES Fortran)

set(FORTRAN_MOD_DIR "${CMAKE_CURRENT_BINARY_DIR}/mod")
file(MAKE_DIRECTORY ${FORTRAN_MOD_DIR})

set(FITPACK_SRC
  src/fitpack_core.F90
  src/fitpack_fitters.f90
  src/fitpack_curves.f90
  src/fitpack_surfaces.f90
  src/fitpack_gridded_splines.f90
  src/fitpack_gridded_surfaces.f90
  src/fitpack_gridded_polar.f90
  src/fitpack_gridded_sphere.f90
  src/fitpack_polar.f90
  src/fitpack_spheres.f90
  src/fitpack_convex_curves.f90
  src/fitpack_parametric.f90
  src/fitpack_parametric_surfaces.f90
  src/fitpack.f90
  src/fitpack_core_c.f90
  src/fitpack_curves_c.f90
  src/fitpack_closed_c.f90
  src/fitpack_constrained_c.f90
  src/fitpack_parametric_c.f90
  src/fitpack_periodic_curves_c.f90
)

add_library(fitpack STATIC ${FITPACK_SRC})

set_target_properties(fitpack PROPERTIES
  Fortran_STANDARD 2018
  Fortran_STANDARD_REQUIRED ON
  Fortran_MODULE_DIRECTORY ${FORTRAN_MOD_DIR}
)

target_include_directories(fitpack
  PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${FORTRAN_MOD_DIR}
)
if(CMAKE_Fortran_IMPLICIT_LINK_DIRECTORIES)
  target_link_directories(fitpack PUBLIC ${CMAKE_Fortran_IMPLICIT_LINK_DIRECTORIES})
endif()
if(CMAKE_Fortran_IMPLICIT_LINK_LIBRARIES)
  target_link_libraries(fitpack PUBLIC ${CMAKE_Fortran_IMPLICIT_LINK_LIBRARIES})
endif()
