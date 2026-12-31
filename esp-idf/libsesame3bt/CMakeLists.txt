cmake_minimum_required(VERSION 3.16)

set(SESAME3BT_DIR "${CMAKE_CURRENT_LIST_DIR}/../../lib/libsesame3bt")

idf_component_register(SRCS
	"${SESAME3BT_DIR}/SesameClient.cpp"
	"${SESAME3BT_DIR}/SesameScanner.cpp"
	INCLUDE_DIRS ${SESAME3BT_DIR})

target_compile_options(${COMPONENT_LIB} PRIVATE
    $<$<COMPILE_LANGUAGE:CXX>:-Wall -Wextra -Wformat=2 -Wconversion -Wtrampolines -Wimplicit-fallthrough -Wsuggest-override>
)
