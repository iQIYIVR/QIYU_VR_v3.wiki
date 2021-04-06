# 1. Packaging Requirements
* The application must be compatible with VR devices.
* The application must be signed. All subsequent versions of your app must also be signed with the same certificate and name.
* You app must not require Android features that aren’t supported on QiYu 3. Such as Google Mobile Services, camera access, HMD touchpad, and more.
* You must use a supported SDK and Unity Engine version, browse more details in QIYU 3 Developer SDK & Document.
* APK files must be less than 3.5 GB in size, but can be accompanied by multiple (up to 5) expansion files up to 3.5 GB each.
* All QiYu applications must be released version and submitted as C++ 64-bit binary files.

# 2. Audio Requirements
* Apps should support 3D audio spatialization. (Recommended)

# 3.Performance Requirements
* The app must use a refresh at least 72 Hz on QiYu 3.
* The app must run for 45 minutes with typical usage without entering thermal throttling Power Save mode.
* The app must either display head-tracked graphics in the headset within 4 seconds of launch or provide a loading indicator in VR.

# 4.Functional Requirements
* The app must install and run without crashes, freezes, or extended unresponsive states.
* Single player apps must pause when the user removes the headset or opens the Flexible Dock.
* The app must not leave the user stuck at any point in the experience.
* The app must not lose the user’s data. Such as saves/settings/downloads/content.
* The application must respond to the HMD’s positional tracking as well as orientation.
* App must only include QiYu HMDs and controllers within the title or Store assets.
* If your app requires Internet connectivity for its core functionality, notify users without an active Internet connection that one is required.
* The app must continue to download content if the user removes the headset.
* The user must be able to reset their forward orientation.
* Headlocked menus and UI elements are generally uncomfortable for the user and should be avoided. (Recommended)
* Users must not get disconnected from a multiplayer match if they press the Home button or remove their HMD.

# 5.Security Requirements
* The app must request the minimum number of permissions required to function.

# 6.Tracking Requirements
* When configuring the submission metadata for your app, it must meet the requirements for either sitting, standing, or roomscale play modes.

# 7.Input Requirements
* In-app menus should be activated with the menu button on the left QiYu controller. (Recommended)
* When picking up objects within the app, use the controller’s grip button rather than the trigger button. (Recommended)

# 8.Asset Requirements
To be added

# 8.Accessibility Requirements
* Application should be playable in its entirety without the use of audio, or provide subtitle options for in-application dialogue and/or sound effects to communicate progress to the user. (Recommended)
* Text and in-app controls and elements necessary for app progression should be clearly legible. When possible, provide options for increased contrast and/or larger user interface (UI) elements. (Recommended)
* When possible, the application should provide clarity and direction to the user through a combination of visual, audio, and/or haptic feedback instead of relying on one form of feedback. (Recommended)
* Applications should provide an option to be played with one hand and/or controller. Ideally, the user can configure their controller options. (Recommended)
* Applications should enable people to edit their display settings such as brightness and contrast to accommodate their visual needs. (Recommended)
* Applications should either provide color blindness options, or use other techniques such as combining color and pattern for easy visual distinction. (Recommended)
* Applications should provide the user with the option to rotate their view without physically moving their head/neck. (Recommended)
* Applications should support multiple locomotion styles when possible. This includes, but is not limited to, teleportation, free locomotion, and snap turning. (Recommended)
* Applications that can be used in sitting or standing mode should provide a setting to enable users to perform all interactions and access information from a fixed position. (Recommended)