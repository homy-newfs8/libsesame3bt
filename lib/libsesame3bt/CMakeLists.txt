cmake_minimum_required(VERSION 3.16)

idf_component_register(SRCS
	src/SesameClient.cpp
	src/SesameScanner.cpp
	INCLUDE_DIRS src)

target_compile_options(${COMPONENT_LIB} PRIVATE
    $<$<COMPILE_LANGUAGE:CXX>:-Wall -Wextra -Wformat=2 -Wconversion -Wtrampolines -Wimplicit-fallthrough -Wsuggest-override>
)
