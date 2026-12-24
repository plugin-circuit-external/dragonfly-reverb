# One of the four Dragonfly reverbs as a WCLAP, CIRCUIT_FORGE_BUNDLE says which: dragonfly-room-reverb and so on, the
# folders in plugins/. See docs/dpf.md in circuit-forge.
cmake_minimum_required(VERSION 3.25)
project(dragonfly-reverb VERSION 3.2.11 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")
set(CIRCUIT_FORGE_BUNDLE "dragonfly-room-reverb" CACHE STRING "Which reverb")

set(ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
set(COMMON "${ROOT}/common")
set(SRC "${ROOT}/plugins/${CIRCUIT_FORGE_BUNDLE}")
set(CIRCUIT_FORGE_DPF "${ROOT}/dpf")
include("${CIRCUIT_FORGE}/cmake/circuit-forge-dpf.cmake")

# FILES_COMMON in the plugins' Makefiles. The editor has the DSP too: it draws the reverb's spectrogram with it
add_library(dragonfly_dsp OBJECT "${SRC}/DSP.cpp" "${COMMON}/kiss_fft/kiss_fft.c" "${COMMON}/kiss_fft/kiss_fftr.c")
foreach(name allpass biquad comb delay delayline earlyref efilter nrev nrevb progenitor progenitor2 revbase slot strev utils zrev zrev2)
    target_sources(dragonfly_dsp PRIVATE "${COMMON}/freeverb/${name}.cpp")
endforeach()

set(BUNDLE "${CMAKE_BINARY_DIR}/${CIRCUIT_FORGE_BUNDLE}.wclap")
if(EMSCRIPTEN)
    add_executable(dragonfly "${SRC}/Artwork.cpp" "${SRC}/UI.cpp" "${COMMON}/AbstractUI.cpp" "${COMMON}/LabelledKnob.cpp"
        "${COMMON}/Selection.cpp" "${COMMON}/Spectrogram.cpp" "${COMMON}/Bitstream_Vera_Sans_Regular.cpp")
    circuit_forge_dpf_editor(dragonfly BUNDLE "${BUNDLE}" INFO "${SRC}")
else()
    add_executable(dragonfly "${SRC}/Plugin.cpp")
    target_compile_definitions(dragonfly PRIVATE WCLAP_DPF_VERSION="${PROJECT_VERSION}" WCLAP_DPF_DESCRIPTION="Reverb")
    circuit_forge_dpf_module(dragonfly BUNDLE "${BUNDLE}" INFO "${SRC}")
endif()
target_link_libraries(dragonfly PRIVATE dragonfly_dsp)

foreach(target dragonfly dragonfly_dsp)
    target_include_directories(${target} PRIVATE "${SRC}" "${COMMON}")
    target_compile_definitions(${target} PRIVATE LIBFV3_FLOAT)
    target_compile_options(${target} PRIVATE $<$<COMPILE_LANGUAGE:CXX>:-Wno-dynamic-exception-spec>) # Freeverb3's throw(...)
endforeach()
target_include_directories(dragonfly_dsp PRIVATE "${CIRCUIT_FORGE_DPF}/distrho")
target_compile_options(dragonfly_dsp PRIVATE ${CIRCUIT_FORGE_COMPILE_OPTIONS})
target_compile_definitions(dragonfly_dsp PRIVATE $<$<CONFIG:Release>:NDEBUG>)
