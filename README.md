
Project Link :- ( https://customcursorfollower.netlify.app/ )


🖱️ Custom Cursor Web Project :-
A visually engaging Custom Cursor Web Application developed using HTML, CSS, and JavaScript.
This project replaces the default browser cursor with a fully customized animated cursor that enhances user interaction and improves UI aesthetics.
The project demonstrates strong knowledge of DOM manipulation, event handling, animations, and real-time UI tracking.

📌 Project Overview :-
The objective of this project is to create a dynamic cursor that follows the user's mouse movement smoothly and responds interactively to user actions such as hovering over elements.
Instead of using the default system cursor, this project:
Tracks mouse coordinates in real-time
Updates cursor position dynamically
Applies animation effects
Enhances user experience with smooth transitions

🚀 Key Features :-
🖱️ Fully custom animated cursor
🎯 Smooth mouse tracking effect
✨ Hover interaction effects
🎨 Modern and clean UI styling
⚡ Real-time DOM updates
📱 Responsive and lightweight design
💡 Optional trailing or scaling animation effect

🛠️ Technologies Used :-
🔹 HTML5 :-
Structured the webpage layout.
Created elements for the custom cursor.

🔹 CSS3 :-
Styled the custom cursor.
Added animation effects and transitions.
Implemented hover effects.
Managed positioning using position: fixed.

🔹 JavaScript (ES6) :-
Captured mouse movement using mousemove event.
Dynamically updated cursor position using:
document.addEventListener("mousemove", function(e) {
    cursor.style.left = e.clientX + "px";
    cursor.style.top = e.clientY + "px";
});

Controlled scaling and hover effects.
Handled real-time interaction logic.
 
🧠 How It Works (Step-by-Step Logic) :-
1️⃣ Default cursor is hidden using CSS:
body {
  cursor: none;
}
2️⃣ A custom cursor element is created using HTML.
3️⃣ JavaScript listens to mouse movement using:

mousemove event :-
4️⃣ The cursor’s position is updated dynamically using:
e.clientX
e.clientY
5️⃣ CSS transitions are applied to create smooth animation effects.
6️⃣ Additional hover effects are triggered when cursor moves over buttons or links.

🎯 Learning Outcomes :-

Through this project, I strengthened my understanding of:-
DOM manipulation
Event listeners
Real-time UI updates
Mouse event handling
CSS transitions and animations
Interactive web design principles

📂 Project Structure :-
CustomCursor/
│
├── index.html
├── style.css
└── script.js

🔮 Future Enhancements :-
Add cursor trailing effect
Add click animation ripple
Add magnetic hover effect

Add theme-based cursor styles

Optimize animation using requestAnimationFrame()
