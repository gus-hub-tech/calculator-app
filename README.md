# Calculator App

A simple, responsive web-based calculator built with HTML, CSS, and JavaScript. Features a dark theme with orange accent colors and supports basic arithmetic operations.

## Features

- **Basic Arithmetic Operations**: Addition (+), Subtraction (-), Multiplication (x), Division (/)
- **Clear Function**: AC (All Clear) button to reset the calculator
- **Responsive Design**: Centered layout that adapts to different screen sizes
- **Dark Theme**: Modern dark interface with orange operator buttons
- **Click Interface**: Interactive buttons with hover effects
- **Real-time Display**: Shows current input and calculation results

## Project Structure

```
calculator-app4/
├── calculator.html          # Main HTML file with calculator layout and JavaScript logic
├── calculator styles.css    # CSS styling for dark theme and responsive design
└── README.md               # Project documentation
```

## Technologies Used

- **HTML5**: Structure and layout using table-based grid
- **CSS3**: Styling with flexbox centering, hover effects, and responsive design
- **Vanilla JavaScript**: Calculator logic and event handling

## How to Use

1. **Open the Calculator**: Open `calculator.html` in any modern web browser
2. **Enter Numbers**: Click digit buttons (0-9) to input numbers
3. **Perform Operations**: 
   - Click operator buttons (+, -, x, /) to select operation
   - Click equals (=) to calculate result
4. **Clear Input**: Click AC button to reset the calculator to 0

## Calculator Layout

```
┌─────────────────┐
│    Display      │
├─────┬─────┬─────┤
│  7  │  8  │  9  │ x │
├─────┼─────┼─────┼───┤
│  4  │  5  │  6  │ - │
├─────┼─────┼─────┼───┤
│  1  │  2  │  3  │ + │
├─────┴─────┼─────┼───┤
│     0     │ AC  │ / │
├───────────┴─────┴───┤
│         =         │
└───────────────────┘
```

## Key Functions

### JavaScript Functions

- `digitBtnPressed(button)`: Handles digit input (0-9)
- `operatorBtnPressed(operator)`: Processes operator selection (+, -, x, /)
- `equalsBtnPressed()`: Calculates and displays result
- `clearInput()`: Resets calculator to initial state

### CSS Features

- Dark theme with `#222` background
- Orange operator buttons (`#ff9900`)
- Hover effects for better user interaction
- Monospace font for display consistency
- Responsive button sizing

## Browser Compatibility

Compatible with all modern web browsers including:
- Chrome
- Firefox
- Safari
- Edge

## Installation & Setup

1. Clone or download the project files
2. Ensure both `calculator.html` and `calculator styles.css` are in the same directory
3. Open `calculator.html` in your web browser
4. No additional dependencies or setup required

## Limitations

- Supports integers only (uses `parseInt()`)
- No decimal point functionality
- No advanced operations (square root, percentage, etc.)
- No keyboard input support
- No calculation history

## Future Enhancements

- Add decimal point support
- Implement keyboard input
- Add memory functions (M+, M-, MR, MC)
- Include scientific calculator functions
- Add calculation history
- Implement error handling for division by zero

## Demo
https://github.com/user-attachments/assets/1f25d9e4-e921-4849-a078-32561accd892


