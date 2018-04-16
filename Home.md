Welcome to the DiarizationVM wiki!

At the moment this is a TODO list for things we want to add to the VM:

 * Wrappers for the newest tools, such that they run in the same way as others
    - accept WAV input
    - produce RTTM output
    - use standard locations / temp folders
    - tools: ToComboSAD, Yunitator, ??
 * Instructions for using Docker as virtualization provider for Vagrant, instead of VirtualBox
    - make sure /var filesystem has space for the layered filesystem Docker insists on using (or work around it!)
    - test on Ubuntu host (er1k) ask for help testing on Windows, OSX hosts
 * Provide tools to
    - break audio into 5 minute chunks
    - (call another tool that does WAV->RTTM processing)
    - concatenate 5 minute RTTMs into one big one
    - do same for WAV->SEG tools?
