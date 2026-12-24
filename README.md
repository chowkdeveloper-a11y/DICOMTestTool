# 🩻 DICOMTestTool - Test DICOM Connections Without Code

[![Download DICOMTestTool](https://img.shields.io/badge/⬇️_Download-DICOMTestTool-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/chowkdeveloper-a11y/DICOMTestTool)
[![Free](https://img.shields.io/badge/Price-100%25_Free-ff69b4?style=for-the-badge)](https://github.com/chowkdeveloper-a11y/DICOMTestTool)
[![macOS](https://img.shields.io/badge/Platform-macOS-8a2be2?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/chowkdeveloper-a11y/DICOMTestTool)
[![Native App](https://img.shields.io/badge/Built_with-Swift_%2B_SwiftUI-f7b500?style=for-the-badge&logo=swift&logoColor=white)](https://github.com/chowkdeveloper-a11y/DICOMTestTool)

DICOMTestTool is a free, native macOS application that lets you check whether your medical imaging equipment, PACS server, or modality workstation can actually talk to each other. Instead of typing commands into a terminal or asking a developer for help, you open a normal-looking app, click a button, and immediately see whether the connection works, what the server replied, and where the problem is. It is built for IT staff, biomedical engineers, radiology technologists, and support teams who need fast answers during setup, troubleshooting, or a go-live day.

**Important:** DICOMTestTool is a connection testing utility only. It is designed for IT and connection testing and is **not** a diagnostic device. Do not use it for clinical diagnosis or medical decision-making.

## 🚀 What Can DICOMTestTool Do?

DICOMTestTool bundles the most common connection tests into a single, easy-to-use window. Each tool runs on its own, shows live progress, and prints a plain result you can copy and paste into an email or support ticket. You do not need to know programming or command-line tools to use any of them.

The application covers the standard DICOM "verbs" that imaging devices use to exchange information:

- **C-ECHO** – the classic "are you there?" ping. Confirms a server is reachable and accepting connections.
- **C-STORE** – sends an image or sample file to a server to verify storage actually works.
- **C-FIND** – searches a server for patients, studies, or series and shows what comes back.
- **C-MOVE** – asks a server to send a study somewhere else, so you can confirm routing is correct.
- **Modality Worklist** – checks whether a scanner can pull the patient schedule from a worklist server.
- **Storage SCP** – turns your Mac into a temporary receiver so a device can send test images to you.
- **Watchdog** – keeps an eye on an endpoint over time and alerts you when it stops responding.
- **Tag Viewer** – opens a DICOM file and lists its internal fields (tags) so you can inspect what is inside.

## ✨ Features at a Glance

- **One-click tests.** Pick a test, enter the connection details, and press Start. No scripts, no config files, no terminal.
- **Plain-language results.** Each run tells you clearly whether it succeeded, failed, or timed out, along with the response the server sent back.
- **Copyable logs.** Every test produces a readable log you can copy straight into an email, ticket, or chat message.
- **Multiple tools in one app.** Echo, store, find, move, worklist, storage receiver, watchdog, and tag viewer are all built in.
- **Native and lightweight.** Built with Swift and SwiftUI, so it launches instantly, feels like a normal Mac app, and does not require a browser or a separate runtime.
- **Watchdog monitoring.** Set an endpoint to be checked at intervals and catch intermittent outages that a single test would miss.
- **Tag inspection.** Open a DICOM file locally and read its contents without sending anything over the network.
- **Completely free.** No license, no account, no subscription, no in-app purchases.

## 💻 System Requirements

DICOMTestTool is a native macOS application. It is not a Windows program and does not run natively on Windows.

- **Operating system:** macOS 13 Ventura or later (macOS 14 Sonoma and later recommended)
- **Processor:** Apple silicon (M1, M2, M3, M4 and later) or Intel-based Mac
- **Memory:** 4 GB RAM or more
- **Disk space:** Around 100 MB of free space
- **Network:** A working network connection to the device or server you want to test
- **Permissions:** Access to your local network, plus firewall approval the first time the app tries to connect

If you are working from a Windows computer, you will need access to a Mac to run the application. Network ports and firewall rules for your PACS or modality should be opened in advance, exactly as they would be for any other DICOM client.

## 📥 Download and Install

Visit this link to download the application:

**[https://github.com/chowkdeveloper-a11y/DICOMTestTool](https://github.com/chowkdeveloper-a11y/DICOMTestTool)**

Follow these steps exactly:

1. Click the link above, or use the green download button at the very top of this page.
2. The link opens the DICOMTestTool project page, where the download for the application is listed. Choose the current version.
3. Once the download finishes, open your Downloads folder and locate the DICOMTestTool item.
4. If the item you received is a disk image or archive, open it to reveal the application inside.
5. Drag DICOMTestTool into your Applications folder.
6. Open your Applications folder and double-click DICOMTestTool.
7. If macOS shows a message asking whether you want to open the app, confirm by choosing Open.
8. If macOS asks for permission to find devices on your local network, choose Allow. This is required so the app can reach your PACS, modality, or worklist server.

The first launch creates a small preferences file so the app can remember the connection details you enter. Nothing is sent anywhere except the addresses you type in yourself.

## 🧭 Your First Test in Five Minutes

You do not need any prior DICOM knowledge to complete your first check. Work through these steps in order.

1. **Open the app.** Double-click DICOMTestTool in your Applications folder.
2. **Collect your connection details.** You will need four pieces of information from whoever administers your PACS or modality: the server address (IP address or hostname), the port number, the called AE Title, and the calling AE Title. AE Titles are simply short names that identify each end of the connection.
3. **Start with C-ECHO.** Choose the C-ECHO tool, type in the four details, and press Start. If you get a success message, your network path and basic configuration are correct.
4. **Move on to the test you actually need.** If echo works but image transfer does not, run C-STORE. If patient lookups fail, run C-FIND. If a scanner cannot pull the schedule, run Modality Worklist.
5. **Read the result.** A success message means the server accepted the request. A failure shows the reason the server gave, or a timeout if no answer arrived at all.
6. **Copy the log.** Use the copy option on the results panel and paste the text into your notes, ticket, or email to the server team.
7. **Repeat with other endpoints.** Save each set of connection details so you can re-run the same test later in one click.

## 🛠️ Troubleshooting

**The test times out without any response.** The most common cause is a firewall or network route issue. Confirm the server address is spelled exactly as given to you, that the port is correct, and that traffic between your Mac and the server is not blocked. Ask the server team whether your Mac's IP address is allowed through.

**The server answers, but rejects the request.** This is usually a naming problem. Check that the called AE Title matches what the server expects, character for character, including capital letters. Then check that the server has your calling AE Title registered in its list of permitted clients.

**Echo succeeds, but image transfer fails.** Echo only proves the connection is open. A storage failure often means the destination storage area is full, the storage permissions are set incorrectly, or the server rejects the specific file you sent. Try a smaller or different sample file and read the returned message.

**The app cannot receive anything in Storage SCP mode.** Your Mac may be blocking the incoming port. Make sure the port you chose is not already in use, allow the app through your firewall, and confirm that the sending device is pointed at your Mac's actual IP address rather than a leftover entry.

**Worklist returns an empty result.** An empty result is not always an error. It often means the search filters were too narrow or the schedule for that day genuinely has no entries. Broaden the date range or remove filters, then run the test again.

**macOS says the app cannot be opened.** Open System Settings, go to Privacy & Security, and look for a message about DICOMTestTool near the bottom of the page. Choose Open Anyway, then launch the app again from your Applications folder.

## ❓ Frequently Asked Questions

**Is DICOMTestTool really free?** Yes. There is no cost, no trial period, and no account to create.

**Do I need to install anything else first?** No. It is a native Mac application and does not require extra runtimes, browsers, or command-line tools.

**Can it replace my PACS or imaging software?** No. It only tests connections. It does not store studies for clinical use, does not display images for reading, and is not intended for diagnosis.

**Will it change anything on my server?** The read-only tests, such as echo and find, only ask questions. The store and move tests do send data, so always use a test server or an approved test folder when you run them.

**Is my data uploaded anywhere?** No. The application only connects to the addresses you type in, and the logs stay on your Mac.

**Can I use it on more than one Mac?** Yes. Install it on each Mac where you need to run connection checks.

**What if I need to test many devices?** Save each connection profile inside the app and switch between them. The Watchdog tool can monitor several endpoints over time so you catch problems before users report them.

## 🛡️ Intended Use

DICOMTestTool is a technical utility for IT staff, biomedical engineers, and support teams performing connection testing, configuration checks, and troubleshooting. It is not a medical device, it is not cleared or approved for clinical use, and it must not be used to make diagnostic or treatment decisions. Always confirm results against your own equipment and your organisation's procedures.

## 🤝 Getting Help and Reporting Issues

If a test behaves unexpectedly, open an issue on the project page and include the log text the app produced, the type of device you were testing against, and what you expected to happen. Logs are the fastest way to get a useful answer.

Project page and downloads: [https://github.com/chowkdeveloper-a11y/DICOMTestTool](https://github.com/chowkdeveloper-a11y/DICOMTestTool)

Keywords: c-echo, c-find, c-store, dicom, dicom-scp, dicom-scu, dicom-tools, healthcare-it, mac-app, macos, medical-imaging, modality-worklist, pacs, radiology, swift, swiftui