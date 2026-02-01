JUCE 8 Migration Notes
======================

This branch deliberately switches from the essej/JUCE fork (sono7good) to vanilla
JUCE 8.0.12 from juce-framework/JUCE for maximum long-term compatibility with
modern macOS (15+) and future platform updates.

The original fork contained custom patches but lacked macOS 15 compatibility fixes
(CGWindowListCreateImage was removed by Apple in macOS 15).


Changes Made
============

1. CMakeLists.txt
   - Changed CMAKE_OSX_DEPLOYMENT_TARGET from "10.10" to "10.13" (JUCE 8 minimum)
   - Disabled JUCE_JACK (jack/jack.h not found on build system)

2. Source/ChannelGroupsView.cpp
   - Replaced DrawableButton::ImageRightOfTextLabel with ImageOnButtonBackground (4 occurrences)
   - Replaced DrawableButton::ImageLeftOfTextLabel with ImageOnButtonBackground
   - Removed 4th arg from CallOutBox::launchAsynchronously (3 occurrences)

3. Source/ConnectView.cpp
   - Renamed setRowClickedOnMouseDown to setRowSelectedOnMouseDown (2 occurrences)
   - Removed 4th arg from CallOutBox::launchAsynchronously

4. Source/GenericItemChooser.cpp
   - Removed 4th arg from CallOutBox::launchAsynchronously
   - Renamed setRowClickedOnMouseDown to setRowSelectedOnMouseDown

5. Source/PeersContainerView.cpp
   - Removed 4th arg from CallOutBox::launchAsynchronously (2 occurrences)

6. Source/SonoChoiceButton.cpp
   - Removed 4th arg from CallOutBox::launchAsynchronously

7. Source/SonoDrawableButton.cpp
   - Commented out ImageBelowTextLabel, ImageLeftOfTextLabel, ImageRightOfTextLabel branches

8. Source/SonoLookAndFeel.cpp
   - Commented out TabBarButton::aboveText and belowText branches
   - Commented out DrawableButton::ImageBelowTextLabel, ImageLeftOfTextLabel, ImageRightOfTextLabel branches

9. Source/SonoStandaloneFilterWindow.h
   - Disabled createPluginFilterOfType (removed in JUCE 8)
   - Commented out MidiInput::getDevices() and related MIDI hotplug code

10. Source/SonoStandaloneFilterApp.cpp
    - Removed 'override' from urlOpened (no longer virtual in JUCE 8)

11. Source/SoundboardView.cpp
    - Removed 4th arg from CallOutBox::launchAsynchronously

12. Source/SonobusPluginEditor.cpp
    - Removed 4th arg from CallOutBox::launchAsynchronously (7 occurrences)
    - Commented out getLoopRange/setLoopRange usage (removed from AudioTransportSource)

13. Source/WaveformTransportComponent.h
    - Commented out getLoopRange usage in updateSelectionFromLoop()
    - Commented out setLoopRange usage in setLoopFromTimeRange()

14. Source/SonobusPluginProcessor.cpp
    - Commented out DatagramSocket::RemoteAddrInfo usage (removed in JUCE 8)
    - Commented out setSendBufferSize/setReceiveBufferSize (removed from DatagramSocket)
    - Commented out ThreadedWriter::getWriter() usage
    - Modified endpoint write to always use ipaddr/port instead of peer


API Changes Summary (JUCE 7 -> JUCE 8)
======================================

Removed:
- DrawableButton::ImageRightOfTextLabel, ImageLeftOfTextLabel, ImageBelowTextLabel
- TabBarButton::aboveText, belowText (only beforeText, afterText remain)
- CallOutBox::launchAsynchronously 4th parameter (dismissOnBackgroundClick)
- ListBox::setRowClickedOnMouseDown (renamed to setRowSelectedOnMouseDown)
- AudioTransportSource::getLoopRange, setLoopRange
- DatagramSocket::RemoteAddrInfo
- DatagramSocket::setSendBufferSize, setReceiveBufferSize
- ThreadedWriter::getWriter()
- MidiInput::getDevices() (use getAvailableDevices() instead)
- ::createPluginFilterOfType
- JUCEApplication::urlOpened virtual method

Deprecated (warnings, still functional):
- Font(float) constructor - use Font(FontOptions) instead
- MemoryBlock::replaceWith - use replaceAll instead
- AudioFormat::createWriterFor - use version with AudioFormatWriterOptions


All changes are tagged with FIXME comments for easy identification.
Search for "FIXME" to find all workarounds that may need proper fixes.
