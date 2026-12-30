cmake_minimum_required(VERSION 3.22)
project(CyberRoom VERSION 1.0.0)
set(CMAKE_CXX_STANDARD 17)

include(FetchContent)
FetchContent_Declare(JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.4
)
FetchContent_MakeAvailable(JUCE)

# Target 1: Plugin VST3 para Monitoring FX en REAPER
juce_add_plugin(CyberRoomVST3
    COMPANY_NAME "CyberRoomAudio"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    FORMATS VST3
    PRODUCT_NAME "Cyber Room"
)
target_sources(CyberRoomVST3 PRIVATE Source/VST3/PluginProcessor.cpp)
target_link_libraries(CyberRoomVST3 PRIVATE juce::juce_audio_utils juce::juce_dsp)

# Target 2: App Standalone de Medición (ECM8000 + Sine Sweep)
juce_add_gui_app(CyberRoomMeasure PRODUCT_NAME "Cyber Room Measure")
target_sources(CyberRoomMeasure PRIVATE Source/Measure/Main.cpp)
target_link_libraries(CyberRoomMeasure PRIVATE juce::juce_audio_utils juce::juce_dsp)
