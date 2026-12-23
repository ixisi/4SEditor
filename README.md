# 4IM3 Studio 2.6

4IM3 Studio is a Windows game editor for creating 2D and 3D games with 4IM3 Script. Edit scenes and interfaces visually, write gameplay in the Script workspace, and playtest or export your project as a standalone Windows game.

## What’s new in 2.6

- **Recent Projects on the Windows taskbar.** Right-click the Studio icon to reopen a recent project or choose **New Project**, **Open Project**, or **Open Script**. If Studio is already open, the shortcut uses that window and checks for unsaved changes before switching projects. Windows controls whether recent items appear.
- **Easier project navigation.** The toolbar’s **Home** button takes you back to the project hub and preserves your open workspace. **File → Close Project** checks for unsaved changes and returns you to Home.
- **Clearer 2D and 3D starters.** Filter templates by game type and see what each starter includes and how to play it.
- **Quick help while scripting.** Hover over a command or property for a short explanation, or open **Documentation** for the searchable language reference.
- **2D and 3D scene switching.** Projects can switch between 2D and 3D scenes during gameplay. The standalone Player correctly scales the 2D scene to fit its window after returning from 3D. Try it in the bundled **Scene Switch Demo**.

## Download and run

1. Download `4IM3-Studio-2.6-Windows-x64.zip` from the repository’s Releases page.
2. Extract the entire ZIP into a writable folder.
3. Open **4IM3 Studio.exe**. Keep the two executables and their runtime folders together so Studio can package exported games.

Studio and its standalone Player run on 64-bit Windows. Standalone editing and playtesting require no separate Python or OBS installation.

## Make your first game

1. On Home, choose **Create a 2D Game** or **Create a 3D Game**. Pick a starter template and create a project folder.
2. Add or select an object in the scene, then edit its properties in the Inspector. Use **UI** to lay out menus and HUDs, and **Script** to write gameplay.
3. Press **Play** to test your changes. Save with **Ctrl+S**.
4. Choose **File → Build Windows Game** to package your game. Share the entire exported folder so the executable can find its scripts and assets.

## Learn more

- Open **Documentation** from Home for the searchable language reference. Hover over a command in Script for quick help.
- Open **Help → Visual Game Tutorials** for guided exercises.
- The release includes sample scripts for a collectible game, image widgets, and a 3D scene. Copy a sample folder into your projects before editing it.

This release uses Qt, PySide6, and Shiboken6 under the GNU LGPL v3. The download includes the corresponding Qt source archives, license texts, and instructions for replacing the runtime libraries. See [Third-party notices](THIRD-PARTY-NOTICES.md).
