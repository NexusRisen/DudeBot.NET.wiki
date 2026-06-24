# Setup & Configuration

To use NexusBot.NET, you'll need a Nintendo Switch with custom firmware and [sys-botbase](https://github.com/olliz0r/sys-botbase) installed.

## Prerequisites

1.  **Hacked Nintendo Switch:** Must be running Atmosphere or another CFW.
2.  **sys-botbase:** A background service on the Switch that allows remote control over USB or WiFi.
3.  **Windows PC:** To run the NexusBot.NET application.
4.  **.NET Desktop Runtime:** Ensure you have the latest .NET runtime installed.

## Installation

1.  Download the latest release of NexusBot.NET.
2.  Extract the files to a folder on your PC.
3.  Open `SysBot.Pokemon.WinForms.exe`.

## Configuration

### Bot Connection
1.  In the WinForms app, navigate to the **Settings** tab.
2.  Enter the **IP Address** of your Switch.
3.  Choose the **Game** you are currently playing.
4.  Select the **Routine** you wish the bot to perform.

### Discord Integration
1.  Go to the **Discord Settings** section.
2.  Provide your **Discord Bot Token**.
3.  Set the **Roles** that are allowed to use the trade commands.
4.  (Optional) Configure the **AI Chatbot Settings** (Requires Hugging Face API Key). See [AI Chatbot](AI-Chatbot) for details.
5.  Restart the bot to apply changes.

### Twitch/YouTube Integration
1.  Navigate to the **Social Settings** section.
2.  Provide the respective login tokens and channel IDs.
3.  Enable announcements to notify your community when the bot starts.
