# Foreword:

I created a very simple pomodoro for OBS ([https://obsproject.com/](https://obsproject.com/)) completely free and open access.
This project does not replace the original project, which is much more complete.
I am not a programmer, so it is (very) likely that this project contains errors. Any suggestions for improvement are welcome!

**This project was assisted by:** ChatGPT, GPT-5 mini model, OpenAI, December 2025

![Texte alternatif](/screenshots/screen.PNG)

# Pomodoro Timer – OBS Widget for Twitch

A clean and customizable Pomodoro timer designed to be displayed on **Twitch streams** using **OBS Browser Source**.  
Includes focus/break sessions, progress ring animation, automatic switching, optional sounds, and a control panel.


## Features

- ⏱️ Pomodoro countdown (Focus + Break)
- 🔄 Automatic session switching
- 🔔 Custom sounds for focus/break transitions
- 🎵 Integrated MP3 alerts (`focus.mp3`, `break.mp3`)
- 🎨 Clean and modern UI (circle progress animation)
- 🛠️ Built-in control panel (pause, skip, reset)
- 🔢 Adjustable focus/break duration
- 🎮 Perfect for Twitch stream overlays (OBS Browser Source)


## How to Use in OBS (Twitch)

Host the widget — Use a local file : 

	1. Put all files in a folder:
	    - `index.html`
	    - `focus.mp3`
		- `break.mp3`
	2. In OBS → *Sources* → **Add → Browser**
	3. For the URL, use a local path (ex: C:\Users\simple_pomodoro_twitch\pomodoro_twitch.html"

## Important: Interactive controls inside OBS  

You can **pause**, **skip to the next session**, **reset**, and **change the focus/break durations directly from OBS** by clicking the small ⚙️ button on the widget.  
All interactions work inside the OBS Browser Source — no external dashboard required.

## Overlay Configuration / Customization (optional)

You can customize the appearance of the Pomodoro widget in the `index.html` and CSS section:

	- Text color: change color in the ".timer" or label styles
	- Font: update font-family (e.g., Calibri, Inter, etc.)
	- Bold: add or remove font-weight: bold
	- Transparent background: keep body background transparent
	- Customize colors: modify progress ring or session colors
	- Sizing: change circle radius, stroke width, or font sizes
