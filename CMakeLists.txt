cmake_minimum_required(VERSION 3.16)
project(avx2-examples LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# Every example targets AVX2, so fail early if the toolchain cannot emit it.
include(CheckCSourceCompiles)
set(CMAKE_REQUIRED_FLAGS "-mavx2")
check_c_source_compiles("
#include <immintrin.h>
int main(void) {
  __m256d a = _mm256_set1_pd(2.0);
  __m256d b = _mm256_add_pd(a, a);
  return (int)_mm256_cvtsd_f64(b) == 4 ? 0 : 1;
}" HAVE_MAVX2)
unset(CMAKE_REQUIRED_FLAGS)

if(NOT HAVE_MAVX2)
  message(FATAL_ERROR "Compiler cannot build AVX2 code with -mavx2")
endif()

enable_testing()

file(GLOB EXAMPLES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/examples/*.c")
foreach(example ${EXAMPLES})
  get_filename_component(name "${example}" NAME_WE)
  add_executable(${name} "${example}")
  target_compile_options(${name} PRIVATE -mavx2 -Wall)
  target_link_libraries(${name} PRIVATE m)
  add_test(NAME ${name} COMMAND ${name})
endforeach()
