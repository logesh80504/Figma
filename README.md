# Ex09 Event Registration Web Application
## Date:18/12/26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Event Registration - logesh s</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f4f6f9;
        }
        header {
            background-color: #1a73e8;
            color: white;
            padding: 16px 24px;
            font-size: 20px;
            font-weight: bold;
        }
        .card {
            background: white;
            width: 360px;
            margin: 40px auto;
            padding: 24px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }
        h2 {
            margin-top: 0;
            margin-bottom: 18px;
        }
        label {
            display: block;
            margin-top: 12px;
            margin-bottom: 4px;
            font-size: 14px;
        }
        input, select {
            width: 100%;
            padding: 8px;
            box-sizing: border-box;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        button {
            width: 100%;
            margin-top: 20px;
            padding: 10px;
            background-color: #1a73e8;
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 15px;
            cursor: pointer;
        }
        footer {
            text-align: center;
            color: #666;
            font-size: 13px;
            margin-top: 24px;
        }
    </style>
</head>
<body>
    <header>Tech Fest 2026 - Event Registration</header>

    <div class="card">
        <h2>Register for Event</h2>
        <form onsubmit="event.preventDefault(); alert('Registered!');">
            <label for="name">Name</label>
            <input type="text" id="name" value="logesh s" required>

            <label for="email">Email</label>
            <input type="email" id="email" placeholder="logesh@example.com" required>

            <label for="roll">Roll Number</label>
            <input type="text" id="roll" value="26019011" required>

            <label for="event">Event</label>
            <select id="event">
                <option>Coding Contest</option>
                <option>UI/UX Design</option>
                <option>Paper Presentation</option>
            </select>

            <button type="submit">Register</button>
        </form>
    </div>

    <footer>Designed by logesh s (26019011)</footer>
</body>
</html>
```
## OUTPUT:

<img width="1344" height="756" alt="exp 9 fwad" src="https://github.com/user-attachments/assets/49c66a5b-ed5b-4234-ac59-8d9d07034611" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
