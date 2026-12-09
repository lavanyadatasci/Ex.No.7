# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date:09/12/2026
# Register no:212225230147
# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.



# Explanation: 
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
Procedure:
1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation.
EXPECTED OUTPUT: - (attached the drive link)
Output (Example Response by LLM):
Personal Productivity Assistant Features:
1. Daily Task Manager:
o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
o Organize tasks by priority and deadline.
o Provide daily summaries and pending items.
2. Smart Scheduler:
o Schedule events and set reminders using contextual understanding.
o Notify user of overlapping appointments or free time slots.
3. Wellness Tips Generator:
o Suggest daily wellness advice (hydration, exercise, screen-time breaks).
o Adapt suggestions based on past user preferences and responses.

## EXPERIMENT: 
AI-ASSISTED PROGRAMMING AND DEBUGGING

## TITLE:
AI-Based Personal Assignment and Deadline Manager Using Prompt Engineering

 effective prompt design techniques.

## AI TOOLS REQUIRED:
1. ChatGPT
2. Google Gemini
3. Claude
4. HTML
5. CSS
6. JavaScript
7. VS Code / Web Browser

## EXPLANATION:

Prompt-based applications use Large Language Models (LLMs) to understand natural language instructions and generate useful responses based on user requirements.

In this experiment, an AI-Based Personal Assignment and Deadline Manager is developed. The application helps students organize academic assignments, manage deadlines, prioritize important tasks, track completion status, and receive productivity suggestions.

The application demonstrates how prompt design can be improved from simple instructions to advanced prompts by adding user requirements, deadlines, priorities, and output formats.

## SELECTED APPLICATION:

AI-Based Personal Assignment and Deadline Manager

The application is designed to help students with:
- Daily assignment management
- Assignment deadline tracking
- Task prioritization
- Pending assignment identification
- Completion status tracking
- Time management suggestions
- Personalized academic recommendations

## PROMPT DESIGN AND EXECUTION

STAGE 1 – BASIC PROMPT

Prompt:

"Act as a student assistant. Create a simple daily assignment schedule with task names, deadlines, and completion status."

Example LLM Response:

Daily Assignment Schedule

Task                     Deadline      Status
Python Assignment        Today         Pending
Digital Electronics      Tomorrow      Pending
Java Practice            Today         Completed
Cloud Computing Notes    Friday        Pending

Observation:

The basic prompt generates a simple assignment list. It provides task names, deadlines, and completion status without considering task importance.

STAGE 2 – CONTEXT-BASED PROMPT

Prompt:

"Act as my personal academic assistant. I have Python programming, Digital Electronics, Java programming, and Cloud Computing assignments. Organize these tasks based on their deadlines and available study time. Give priority to assignments due today."

Example LLM Response:

Task                    Priority      Suggested Duration
Python Programming      High          60 minutes
Digital Electronics     Medium        45 minutes
Java Programming       High          50 minutes
Cloud Computing        Low           30 minutes

Observation:

Adding academic subjects, deadlines, and available time produces a more useful and personalized assignment plan.

STAGE 3 – ADVANCED PROMPT

Prompt:

"Act as an intelligent academic task manager. Organize my assignments based on urgency, difficulty, and deadlines. Give the highest priority to overdue and upcoming assignments. Divide the available study time into focused sessions with short breaks. Display the result in a structured table and provide productivity suggestions."

Example LLM Response:

Time Block       Activity                     Priority
0–50 min         Complete Python Assignment   High
50–60 min        Short Break                  -
60–110 min       Complete Java Assignment     High
110–120 min      Short Break                  -
120–160 min      Digital Electronics Record   Medium
160–170 min      Short Break                  -
170–200 min      Cloud Computing Notes        Low

Productivity Tip:
Complete assignments with approaching deadlines first. Divide large assignments into smaller tasks and check their completion status regularly.

Observation:

The advanced prompt generates a more organized response because it includes:
- User role
- Assignment details
- Deadline requirements
- Task difficulty
- Priority levels
- Available study time
- Break duration
- Expected output format

PROCEDURE:

1. Identify a personal academic problem that can be solved using an LLM.
2. Select assignment and deadline management as the application area.
3. Define the main features of the application.
4. Create basic prompts for organizing assignments.
5. Improve prompts by adding deadlines, priorities, and task difficulty.
6. Generate responses using ChatGPT, Google Gemini, and Claude.
7. Develop a simple web-based interface using HTML, CSS, and JavaScript.
8. Allow users to enter assignment names, deadlines, and priorities.
9. Generate an organized assignment schedule.
10. Track pending and completed assignments.
11. Analyze how prompt refinement improves the quality of generated responses.

APPLICATION DEVELOPMENT

The application is developed using HTML, CSS, and JavaScript.

Main Features:
- Add academic assignments.
- Select assignment priority.
- Enter assignment deadlines.
- View pending and completed tasks.
- Generate an assignment schedule.
- Receive productivity suggestions.

HTML, CSS AND JAVASCRIPT CODE

Save the following program as index.html and open it in a web browser.

```
<!DOCTYPE html>
<html>
<head>
    <title>AI Assignment Manager</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f2f5fa;
            padding: 25px;
        }

        .container {
            max-width: 850px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 12px;
        }

        h1 {
            text-align: center;
            color: #243b67;
        }

        input, select {
            padding: 10px;
            margin: 5px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        input {
            width: 95%;
        }

        button {
            background: #315efb;
            color: white;
            padding: 10px 15px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin: 5px;
        }

        .task, .plan-item {
            background: #eef3ff;
            padding: 12px;
            margin: 10px 0;
            border-radius: 6px;
        }

        .high {
            border-left: 5px solid red;
        }

        .medium {
            border-left: 5px solid orange;
        }

        .low {
            border-left: 5px solid green;
        }

        .completed {
            text-decoration: line-through;
            opacity: 0.6;
        }

        .tip {
            background: #fff4d6;
            padding: 12px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>AI Assignment Manager</h1>

    <p>Organize assignments and manage academic deadlines.</p>

    <h3>Add Assignment</h3>

    <input type="text" id="taskName"
           placeholder="Enter assignment name">

    <br>

    <label>Deadline:</label>
    <input type="date" id="deadline">

    <br>

    <label>Priority:</label>

    <select id="priority">
        <option value="high">High</option>
        <option value="medium">Medium</option>
        <option value="low">Low</option>
    </select>

    <button onclick="addTask()">Add Task</button>

    <h3>My Assignments</h3>

    <div id="taskList"></div>

    <label>Available Time:</label>

    <select id="hours">
        <option value="2">2 Hours</option>
        <option value="3">3 Hours</option>
        <option value="4" selected>4 Hours</option>
        <option value="5">5 Hours</option>
        <option value="6">6 Hours</option>
    </select>

    <button onclick="generatePlan()">
        Generate Assignment Plan
    </button>

    <h3>Generated Schedule</h3>

    <div id="studyPlan">
        Add assignments to generate a schedule.
    </div>

    <div class="tip" id="tip">
        Productivity Tip: Complete urgent assignments first.
    </div>

</div>

<script>

let tasks = [];

function addTask() {

    let name = document.getElementById("taskName").value.trim();

    let deadline = document.getElementById("deadline").value;

    let priority = document.getElementById("priority").value;

    if (name === "" || deadline === "") {
        alert("Enter assignment name and deadline.");
        return;
    }

    tasks.push({
        name: name,
        deadline: deadline,
        priority: priority,
        completed: false
    });

    document.getElementById("taskName").value = "";
    document.getElementById("deadline").value = "";

    displayTasks();
}

function displayTasks() {

    let list = document.getElementById("taskList");

    list.innerHTML = "";

    tasks.forEach((task, index) => {

        let div = document.createElement("div");

        div.className = "task " + task.priority;

        let name = document.createElement("span");
        name.textContent = task.name + " | " + task.deadline;

        if (task.completed) {
            name.classList.add("completed");
        }

        let status = document.createElement("span");
        status.textContent = task.completed ? "Completed" : "Pending";

        let complete = document.createElement("button");
        complete.textContent = task.completed ? "Undo" : "Complete";

        complete.onclick = function() {
            tasks[index].completed = !tasks[index].completed;
            displayTasks();
        };

        let remove = document.createElement("button");
        remove.textContent = "Remove";

        remove.onclick = function() {
            tasks.splice(index, 1);
            displayTasks();
        };

        div.appendChild(name);
        div.appendChild(status);
        div.appendChild(complete);
        div.appendChild(remove);

        list.appendChild(div);
    });
}

function generatePlan() {

    let pending = tasks.filter(task => !task.completed);

    if (pending.length === 0) {
        alert("Add at least one pending assignment.");
        return;
    }

    let totalMinutes =
        Number(document.getElementById("hours").value) * 60;

    let breakMinutes = (pending.length - 1) * 10;

    let studyMinutes = totalMinutes - breakMinutes;

    if (studyMinutes < pending.length) {
        alert("Available time is too short for all tasks.");
        return;
    }

    let priorityValue = {
        high: 3,
        medium: 2,
        low: 1
    };

    pending.sort((a, b) => {

        if (a.deadline !== b.deadline) {
            return a.deadline.localeCompare(b.deadline);
        }

        return priorityValue[b.priority] -
               priorityValue[a.priority];
    });

    let duration = Math.floor(studyMinutes / pending.length);

    let output = document.getElementById("studyPlan");

    output.innerHTML = "";

    pending.forEach((task, index) => {

        let div = document.createElement("div");

        div.className = "plan-item";

        div.textContent =
            "Session " + (index + 1) +
            " | " + task.name +
            " | Priority: " + task.priority +
            " | Deadline: " + task.deadline +
            " | Duration: " + duration + " minutes";

        output.appendChild(div);

        if (index < pending.length - 1) {

            let breakDiv = document.createElement("div");

            breakDiv.className = "plan-item";
            breakDiv.textContent = "Break: 10 minutes";

            output.appendChild(breakDiv);
        }
    });

    generateTip(pending);
}

function generateTip(pending) {

    let tip = document.getElementById("tip");

    let urgent = pending.some(task => {
        let due = new Date(task.deadline + "T00:00:00");
        let today = new Date();
        today.setHours(0, 0, 0, 0);

        return due <= today;
    });

    if (urgent) {
        tip.textContent =
            "Productivity Tip: Complete overdue or urgent assignments first.";
    } else {
        tip.textContent =
            "Productivity Tip: Complete high-priority assignments and take short breaks.";
    }
}

</script>

</body>
</html>
```

EXAMPLE INPUT

Assignment              Deadline       Priority
Python Programming      10-12-2026     High
Digital Electronics    11-12-2026     Medium
Java Programming       12-12-2026     High
Cloud Computing        13-12-2026     Low

Available Study Time: 4 Hours

EXPECTED OUTPUT

AI Assignment Manager

Generated Assignment Schedule:

Session 1: Python Programming
Duration: 52 minutes
Priority: High

10-minute break

Session 2: Digital Electronics
Duration: 52 minutes
Priority: Medium

10-minute break

Session 3: Java Programming
Duration: 52 minutes
Priority: High

10-minute break

Session 4: Cloud Computing
Duration: 52 minutes
Priority: Low

Productivity Tip:
Complete urgent assignments first.

The application arranges assignments according to deadlines and priorities, displays their completion status, and divides available study time into focused sessions.

Note: The HTML application uses rule-based scheduling. The LLM prompts are used separately to demonstrate AI-generated recommendations. Actual API integration is required for live AI responses.

PERSONALIZATION AND PREFERENCE ADAPTATION

The assistant can be improved by remembering student preferences such as:

- Preferred assignment completion time.
- Frequently used programming languages.
- Preferred task priority.
- Daily available study hours.
- Difficult academic subjects.
- Preferred break duration.

For example, if a student prefers completing programming assignments first, future prompts can include this preference to generate a more suitable assignment schedule.

PROMPT PROGRESSION ANALYSIS

Prompt Type       Information Provided                     Output Quality
Basic Prompt      General assignment request                Basic
Context Prompt    Assignment names and deadlines            Personalized
Priority Prompt   Task importance and urgency                More practical
Advanced Prompt   Deadlines, difficulty, available time      Highly structured

## OBSERVATIONS

1. Basic prompts generated simple assignment lists.
2. Context-based prompts produced personalized results.
3. Priority-based prompts arranged important tasks first.
4. Deadline information helped identify urgent assignments.
5. Advanced prompts generated more structured schedules.
6. Persona-based prompting improved the relevance of responses.
7. Different LLM tools generated different approaches for the same task.

## ADVANTAGES

1. Reduces manual assignment planning.
2. Helps manage academic deadlines.
3. Improves time management.
4. Prioritizes important assignments.
5. Tracks pending and completed tasks.
6. Provides personalized productivity suggestions.
7. Demonstrates practical applications of prompt engineering.

## LIMITATIONS

1. LLM responses depend on prompt quality.
2. Generated schedules may require manual verification.
3. Automatic reminders require notification integration.
4. Persistent user preferences require database storage.
5. Actual AI responses require API integration.
6. AI recommendations should be verified by the user.

## CONCLUSION

The experiment demonstrated the development of a prompt-based AI Assignment and Deadline Manager using Large Language Models.

Different prompt techniques were tested, starting from basic prompts and progressing towards context-based and advanced prompts.

The application helps students organize assignments, manage deadlines, prioritize academic tasks, and track completion status.

The experiment showed that detailed prompts containing user requirements, deadlines, priorities, and output formats produce more useful and personalized responses.

# Result: 
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
