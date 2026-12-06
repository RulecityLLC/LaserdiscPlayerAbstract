
# for convenience
set(header_path "${CMAKE_SOURCE_DIR}/include/ldp-abst")

# headers to be installed
set(LDP_ABST_PUBLIC_INCLUDE
		${header_path}/datatypes.h
		${header_path}/field.h
		${header_path}/ldp_search_delay.h
		${header_path}/ldpc.h
		${header_path}/VBICompact.h
		${header_path}/VBIMini.h
		)

# source files to be built
set(LDP_ABST_SRCS
		ldp_search_delay.c
		ldpc.c
		VBICompact.c
)

add_library(ldp_abst ${LDP_ABST_PUBLIC_INCLUDE} ${LDP_ABST_SRCS} )

# So that anything that links to our lib gets the headers for all dependencies
target_include_directories(ldp_abst PUBLIC

		# this will be populated when installing but blank when building
		# for client in install mode
		$<INSTALL_INTERFACE:${include_dest}>

		# this will be populated when building but blank when installing
		$<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/include>)

install(FILES ${LDP_ABST_PUBLIC_INCLUDE} DESTINATION "${include_dest}/ldp-abst")

# goes into lib_dest so that Debug/Release is taken into account
install(TARGETS ldp_abst EXPORT ldp_abst DESTINATION "${lib_dest}")

#########################################################################################

# This library is separate because it's written in C++ and the AVR builds can only consume C libraries.
# LDP_ABST_BUILD_UTIL (see the top-level CMakeLists.txt) turns it off for AVR builds.
# The unit tests rely on it, so it is always built when BUILD_TESTING is on.
if (BUILD_TESTING OR LDP_ABST_BUILD_UTIL)

  # headers to be installed
  set(LDP_ABST_UTIL_PUBLIC_INCLUDE
		${header_path}/mpo_deleter.h
		${header_path}/VBIParse.h
		${header_path}/VideoStandard.h
		)

  add_library(ldp_abst_util ${LDP_ABST_UTIL_PUBLIC_INCLUDE} VBIParse.cpp)

  # So that anything that links to our lib gets the headers for all dependencies
  target_include_directories(ldp_abst_util PUBLIC

		# this will be populated when installing but blank when building
		# for client in install mode
		$<INSTALL_INTERFACE:${include_dest}>

		# this will be populated when building but blank when installing
		$<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/include>)

  # for mutation testing (we don't want to change all CXX flags because we don't want to mutate test runners/frameworks)
  if(DEFINED LDP_ABST_UTIL_COMPILE_OPTIONS)
    target_compile_options(ldp_abst_util PRIVATE SHELL:${LDP_ABST_UTIL_COMPILE_OPTIONS})
  endif()

  # VBIParse calls into VBICompact, which is part of ldp_abst
  target_link_libraries(ldp_abst_util PUBLIC ldp_abst)

  install(FILES ${LDP_ABST_UTIL_PUBLIC_INCLUDE} DESTINATION "${include_dest}/ldp-abst")

  # goes into lib_dest so that Debug/Release is taken into account
  install(TARGETS ldp_abst_util EXPORT ldp_abst DESTINATION "${lib_dest}")

endif()