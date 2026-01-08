# Anime Image Slider

A dynamic and interactive image slider featuring popular anime characters. This project demonstrates a smooth card-stacking transition effect using vanilla HTML, CSS, and JavaScript.

## 🌟 Features

- **Interactive Slider**: Navigate through anime characters using "Next" and "Prev" buttons.
- **Smooth Animations**: CSS transitions for seamless movement and fading effects.
- **Dynamic Content**: Displays character names, descriptions, and a "See More" button.
- **Card Stacking Layout**: visualizes upcoming slides as a stack on the right side.
- **Responsive Design**: Adapts the layout for a better user experience.

## 🛠️ Technologies Used

- **HTML5**: Structure of the webpage.
- **CSS3**: Styling, layout, and animations (`transition`, `keyframes`, `nth-child` logic).
- **JavaScript (ES6)**: Logic for the slider functionality (DOM manipulation).
- **FontAwesome**: Icons for navigation buttons.

## 🚀 How to Use

1. **Clone the repository** (if applicable) or download the source code.
2. **Open the project folder**.
3. **Launch the application**:
   - Simply double-click on `index.html` to open it in your preferred web browser.
   - Alternatively, you can use a live server extension (like Live Server in VS Code) for a better development experience.

## 📂 Project Structure

```text
├── index.html      # Main HTML file
├── style.css       # Styles and animations
├── app.js          # Switch slider logic
├── images/         # Directory containing images
└── README.md       # Project documentation
```

## 📝 Code Overview

### JavaScript Logic (`app.js`)
The slider works by manipulating the DOM elements of the list items.
- **Next Button**: Moves the *first* item to the *end* of the list, causing the second item to shift into the main view.
- **Prev Button**: Moves the *last* item to the *beginning* of the list, restoring the previous view.

```javascript
// Example logic
next.addEventListener('click', function(){
    let items = document.querySelectorAll('.item')
    document.querySelector('.slide').appendChild(items[0])
})
```

### CSS Styling (`style.css`)
The layout relies heavily on `position: absolute` and `nth-child` selectors to position the "active" slide and the "upcoming" stack. Animation keyframes handle the entrance of text content.

## 🎨 Credits

- Project created for educational purposes.
- Images sourced for demonstration (Naruto, Bleach, One Piece, DBZ, AOT).

---
*Feel free to explore and modify the code to add your own characters!*
