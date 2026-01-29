
# QuickTransApp

Small macOS SwiftUI demo that performs quick file-based transcription using `SFSpeechRecognizer` and `SFSpeechURLRecognitionRequest`.

Status
- Project wired with an Xcode project: `QuickTransApp.xcodeproj`.
- `SWIFT_VERSION` set to **5.9** in project build settings.
- An entitlements file `QuickTransApp.entitlements` was added and the project is configured to use it.
- `Info.plist` includes `NSSpeechRecognitionUsageDescription`.

Files
- `QuickTransApp.swift` — app entry
- `ContentView.swift` — UI and file picker
- `Transcriber.swift` — `SFSpeechRecognizer` + `SFSpeechURLRecognitionRequest` logic
- `QuickTransApp.entitlements` — enables speech recognition capability
- `Info.plist` — usage description added

How to open and run
1. Open the folder in Xcode:

```bash
cd ~/Downloads/AppleSpeech/QuickTransApp
open -a Xcode .
```

2. In Xcode, select the `QuickTransApp` project and then the app target.
3. (Optional) In *Signing & Capabilities* set your Team and a valid signing identity for the target.
4. Confirm *Speech Recognition* appears under *Signing & Capabilities*. The entitlements file is already referenced in the project.
5. Build and run on your Mac. Use the "Choose Audio File" button to select an audio file (`.m4a`, `.wav`, `.mp3`, `.caf`, `.aiff`).

Notes and troubleshooting
- If Xcode prompts about Swift migration, the project now targets Swift 5.9; set *Swift Language Version* to *5.9* or *Latest* in Build Settings if required.
- If you plan to add live microphone capture later, add `NSMicrophoneUsageDescription` to `Info.plist` and request AV audio session permission.
- Ensure the target's bundle identifier and signing team are configured before distributing or running on other machines.

Behavior
- First transcription attempt will request speech authorization. After authorization, selecting a supported audio file starts a file-based transcription and displays the final transcript.


# Speech2TextRecorder
