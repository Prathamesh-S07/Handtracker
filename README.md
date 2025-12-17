# AI Rock-Paper-Scissors using Hand Gestures

## Project Description
This project implements an AI-powered Rock-Paper-Scissors game that uses hand gestures as input. The system leverages computer vision techniques to recognize hand gestures and determine the player's choice. The AI then plays against the user, making its own choice to compete in the game.

## Features
- Real-time hand gesture recognition using OpenCV.
- AI opponent to play against.
- Interactive and fun gameplay experience.

## Requirements
- Python 3.11 or higher
- OpenCV (`cv2`)

## Installation
1. Clone the repository or download the project files.
2. Install the required Python packages:
   ```bash
   pip install opencv-python
   ```

## How to Run
1. Navigate to the project directory.
2. Run the `rps_ai.py` script:
   ```bash
   python rps_ai.py
   ```

## How It Works
1. The system uses your webcam to capture real-time video.
2. Hand gestures are detected and classified as Rock, Paper, or Scissors.
3. The AI makes its choice, and the winner is determined based on the rules of the game.

## File Structure
- `rps_ai.py`: Main script to run the game.
- `README.md`: Project documentation.

## Future Improvements
- Add more hand gestures for extended gameplay.
- Improve AI decision-making using machine learning.
- Enhance the user interface.

## License
This project is open-source and available under the MIT License.