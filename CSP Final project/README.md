Sign Language Recognition System 🤟

A real-time sign language recognition web application that detects and translates American Sign Language (ASL) and Indian Sign Language (ISL) gestures using computer vision and machine learning.
Features ✨

Dual Language Support: Switch between ASL (American Sign Language) and ISL (Indian Sign Language)
Two Recognition Modes:

Words/Gestures Mode: Recognizes common phrases and words like "Hello", "Thank You", "I Love You", etc.
Alphabet Mode: Recognizes individual letters for fingerspelling (A-Z)


Real-time Detection: Uses MediaPipe Hands for accurate hand landmark tracking
Visual Feedback:

Live camera feed with hand skeleton overlay
Real-time detection display
Finger state visualization for alphabet mode


Statistics Tracking: Monitor detection count, confidence levels, and unique signs
Responsive Design: Modern, gradient UI with glassmorphism effects

Technologies Used 🛠️

MediaPipe Hands: Google's hand tracking solution for detecting 21 hand landmarks
HTML5 Canvas: For rendering hand landmarks and connections
Vanilla JavaScript: Core application logic and gesture recognition
CSS3: Modern styling with gradients, backdrop filters, and animations
Machine Learning: Custom MLP classifier for alphabet recognition

Supported Gestures 👋
ASL Words/Gestures

Hello
Thank You
I Love You
Yes
No
Please
Sorry
Help
Stop

ISL Words/Gestures

Namaste
Thank You
Yes
No
Please
Sorry
Good
Bad
I Love You

Alphabet Recognition
Best recognized letters: A, B, C, D, E, F, I, K, L, O, U, V, W, Y
How It Works 🔍

Hand Detection: MediaPipe identifies hand landmarks in real-time from webcam feed
Feature Extraction: Analyzes finger positions, hand orientation, and motion patterns
Gesture Recognition:

For words: Rule-based matching against gesture patterns
For letters: MLP classifier analyzes finger states and hand geometry


Stability Filtering: Requires consistent detection over multiple frames to prevent false positives
Output Display: Shows recognized gestures/letters with confidence scores

Installation & Setup 💻

Clone or download this repository
Ensure you have a local web server installed (e.g., Live Server for VS Code)
Open index.html in your browser via the web server
Allow camera permissions when prompted

Note: The application requires HTTPS or localhost to access the webcam due to browser security policies.
Usage Instructions 📖

Start the Application:

Click the "▶️ Start" button to activate the camera
Position yourself so your hand is clearly visible in the frame


Select Mode:

Choose between "💬 Words/Gestures" or "🔤 Alphabet" mode
Select language: "🇺🇸 ASL" or "🇮🇳 ISL"


Perform Gestures:

Make sign language gestures in front of the camera
Hold each gesture steady for 2-3 seconds for detection
Ensure good lighting and clear hand visibility


View Results:

Detected gestures appear in the output box
Monitor statistics: detection count, confidence, and unique signs
In alphabet mode, see finger states (extended/folded) for each finger


Controls:

Stop: Pause detection and turn off camera
Clear: Reset output text and statistics



Tips for Better Recognition 💡

Keep your hand at chest height
Ensure adequate lighting
Hold gestures steady for 2-3 seconds
Position hand clearly within camera frame
Avoid cluttered backgrounds
Keep hand fully visible (don't cut off fingers)
For alphabet mode, refer to ASL alphabet charts for proper hand shapes

Browser Compatibility 🌐

Chrome/Edge (Recommended)
Firefox
Safari (with camera permissions)
Requires modern browser with WebRTC support

Project Structure 📁
sign-language-recognition/
├── index.html          # Main application file
├── settings.json       # VS Code Live Server settings
└── README.md          # This file
Technical Details ⚙️
Hand Landmarks
Uses 21 hand landmarks provided by MediaPipe:

Wrist (0)
Thumb (1-4)
Index finger (5-8)
Middle finger (9-12)
Ring finger (13-16)
Pinky finger (17-20)

Recognition Algorithm

Gesture Mode: Rule-based pattern matching using landmark positions and motion detection
Alphabet Mode: Custom MLP classifier analyzing:

Finger extension states
Hand curvature
Inter-finger distances
Landmark relationships



Performance

Runs at 20-30 FPS on most modern devices
Detection confidence typically 85-92%
Stability threshold: 15 frames for words, 20 frames for letters

Limitations ⚠️

Single hand detection only
Best results with clear lighting and simple backgrounds
Some complex letters may have lower accuracy
Requires stable hand positioning
Motion-dependent gestures need practice

Future Enhancements 🚀

 Two-handed gesture support
 Additional language support
 Deep learning model for improved accuracy
 Gesture recording and playback
 Speech synthesis for detected signs
 Mobile app version
 Expanded vocabulary

Credits 🙏

MediaPipe Hands: Google's hand tracking solution
Built with vanilla JavaScript for maximum compatibility
Inspired by accessibility and inclusive communication

License 📄
This project is open source and available for educational purposes.
Contributing 🤝
Contributions, issues, and feature requests are welcome! Feel free to improve the gesture recognition algorithms or add new sign language gestures.