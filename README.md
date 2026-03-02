# 💡 Smart Bulb Control System with Voice

A real-time smart bulb control application that allows users to control lights using:
- **Web UI Buttons** - Click to turn bulbs ON/OFF
- **Voice Commands** - Use speech recognition to toggle bulbs

## Features
- 🎯 Simple and intuitive web interface
- 🎤 Voice command support (say "on" or "off")
- 🌐 MQTT-based communication for real-time control
- 📱 Responsive design
- 🔗 Cloud-based MQTT broker integration

## How It Works
The application uses:
- **Frontend**: HTML5, CSS, JavaScript
- **Communication**: MQTT protocol via HiveMQ broker
- **Voice**: Web Speech API for voice recognition
- **Topic**: `house/bulb` for publish/subscribe

## Getting Started
1. Open `index.html` in a web browser
2. Wait for "Connected" status to appear
3. Use buttons or voice commands to control the bulb

## Voice Commands
- Say "**on**" to turn the bulb ON
- Say "**off**" to turn the bulb OFF

## Installation
Simply clone the repository and open `index.html` in your browser. No additional packages required!

```bash
git clone https://github.com/yourusername/Smart-Bulb-Control-System.git
cd Smart-Bulb-Control-System
# Open index.html in your browser
```

## Browser Compatibility
- Chrome/Chromium-based browsers (recommended for voice features)
- Firefox
- Edge
- Safari

## License
MIT License

## Author
Smart Home Automation Project
