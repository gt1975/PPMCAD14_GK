<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Multi-Feature App</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <header>
        <h1>Welcome to My Multi-Feature App</h1>
        <button id="theme-toggle">Toggle Dark/Light Mode</button>
    </header>

    <main>
        <!-- Feature 1: Counter -->
        <section id="counter-feature">
            <h2>Interactive Counter</h2>
            <p>Count: <span id="counter-display">0</span></p>
            <button id="increment-button">Increment</button>
        </section>

        <!-- Feature 2: To-Do List -->
        <section id="todo-feature">
            <h2>Simple To-Do List</h2>
            <form id="todo-form">
                <input type="text" id="todo-input" placeholder="Add a new task..." required>
                <button type="submit">Add Task</button>
            </form>
            <ul id="todo-list"></ul>
        </section>

        <!-- Feature 3: Text Changer -->
        <section id="text-changer-feature">
            <h2>Dynamic Text Changer</h2>
            <p id="dynamic-text">Click the button to change this text.</p>
            <button id="text-change-button">Change Text</button>
        </section>

        <!-- Feature 4: Form with Validation -->
        <section id="form-feature">
            <h2>Contact Form</h2>
            <form id="contact-form">
                <input type="email" id="email-input" placeholder="Enter your email" required>
                <button type="submit">Submit</button>
                <p id="validation-message"></p>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 Multi-Feature App. All rights reserved.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
