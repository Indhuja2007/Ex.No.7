# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Name: INDHUJA.K
# Register no: 212225040133

# Aim: 
To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.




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


## SELECTED APPLICATION:

### AI-Based Student Study Planner

The assistant provides the following features:

1. Daily study planning.
2. Assignment prioritization.
3. Examination preparation.
4. Break scheduling.
5. Productivity suggestions.
6. Personalized study recommendations.
7. General academic queries.

# PROMPT DESIGN AND EXECUTION

## STAGE 1: BASIC PROMPT

### Prompt:
```
"Act as a student productivity assistant. Create a simple
study plan for today containing study sessions, breaks,
and revision time."
```
### Example LLM Response:

**Today's Study Plan**

| Time | Activity |
|---|---|
| 9:00 AM – 10:00 AM | Study Mathematics |
| 10:00 AM – 10:15 AM | Short Break |
| 10:15 AM – 11:15 AM | Study Programming |
| 11:15 AM – 11:30 AM | Break |
| 11:30 AM – 12:00 PM | Revise Important Concepts |

**Observation:**

The basic prompt generates a general study timetable without considering personal priorities.

## STAGE 2: CONTEXT-BASED PROMPT

### Prompt:
```
"Act as my personal study planner. I need to study
Python Programming, Digital Electronics, and Cloud
Computing today. I have 4 hours available. Give higher
priority to Python Programming and include short breaks
between sessions."
```
### Example LLM Response:

| Duration | Task | Priority |
|---|---|---|
| 90 min | Python Programming | High |
| 10 min | Break | - |
| 60 min | Digital Electronics | Medium |
| 10 min | Break | - |
| 50 min | Cloud Computing | Medium |
| 20 min | Python Revision | High |

**Observation:**

Adding subjects, available time, and priority information produces a more personalized and practical study plan.

## STAGE 3: ADVANCED PROMPT

### Prompt:
```
"Act as an intelligent academic productivity assistant.
Create a structured 4-hour study schedule. Give first
priority to Python Coding Practice and Assignment Completion.
Include Digital Electronics Revision and Cloud Computing Notes.
Add 10-minute breaks between study sessions. Allocate time
according to task priority and provide the output in a table
with task name, duration, and priority. Also provide one
productivity tip."
```
### Example LLM Response:

| Time Block | Activity | Priority |
|---|---|---|
| 0–60 min | Python Coding Practice | High |
| 60–70 min | Break | - |
| 70–125 min | Assignment Completion | High |
| 125–135 min | Break | - |
| 135–180 min | Digital Electronics Revision | Medium |
| 180–190 min | Break | - |
| 190–230 min | Cloud Computing Notes | Medium |
| 230–240 min | Quick Review | High |

**Productivity Tip:** Keep the phone away during high-priority study sessions and complete one task before switching to another.

**Observation:**

The advanced prompt produces a more structured response because it includes the user role, available time, subject priorities, session duration, and output expectations.

---

# PROCEDURE:

1. Identify the personal problem to be solved using an LLM.
2. Select academic planning as the application area.
3. Define the main features of the assistant.
4. Create simple prompts for basic study planning.
5. Refine prompts by adding subjects, priorities, and available study time.
6. Generate responses using ChatGPT or other LLM tools.
7. Develop a simple web-based interface to simulate interaction with the assistant.
8. Allow the user to enter tasks and priorities.
9. Generate a study plan based on the entered information.
10. Modify future recommendations according to user preferences.
11. Analyse how prompt refinement improves output quality.

# APPLICATION CODE

Create a file named `index.html` and add the following code.

```html
<!DOCTYPE html>
<html>
<head>
<title>AI Student Study Planner</title>

<style>
body {
    font-family: Arial;
    background: #f3f6fb;
    padding: 30px;
}

.container {
    max-width: 700px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 12px;
}

h1 {
    text-align: center;
    color: #243b67;
}

input, select, button {
    padding: 10px;
    margin: 5px;
}

button {
    background: #315efb;
    color: white;
    border: none;
    cursor: pointer;
}

.task {
    padding: 10px;
    margin: 5px;
    background: #eef3ff;
}

.plan {
    margin-top: 20px;
}
</style>
</head>

<body>

<div class="container">

<h1>AI Student Study Planner</h1>

<p>Add your academic tasks and generate a study plan.</p>

<input id="taskInput" placeholder="Enter your task">

<select id="priority">
<option value="High">High Priority</option>
<option value="Medium">Medium Priority</option>
<option value="Low">Low Priority</option>
</select>

<button onclick="addTask()">Add Task</button>

<h3>My Tasks</h3>
<div id="taskList"></div>

<h3>Available Study Time</h3>

<select id="hours">
<option value="2">2 Hours</option>
<option value="3">3 Hours</option>
<option value="4" selected>4 Hours</option>
<option value="5">5 Hours</option>
<option value="6">6 Hours</option>
</select>

<button onclick="generatePlan()">Generate Study Plan</button>

<div class="plan">
<h3>Generated Study Plan</h3>
<div id="studyPlan"></div>
</div>

</div>

<script>

let tasks = [];

function addTask() {

    let task = document.getElementById("taskInput").value;
    let priority = document.getElementById("priority").value;

    if (task === "") {
        alert("Enter a task");
        return;
    }

    tasks.push({task, priority});

    document.getElementById("taskInput").value = "";

    displayTasks();
}

function displayTasks() {

    let list = document.getElementById("taskList");

    list.innerHTML = "";

    tasks.forEach((item, index) => {

        list.innerHTML +=
        `<div class="task">
        ${item.task} - ${item.priority}
        <button onclick="removeTask(${index})">Remove</button>
        </div>`;

    });
}

function removeTask(index) {

    tasks.splice(index, 1);

    displayTasks();
}

function generatePlan() {

    if (tasks.length === 0) {
        alert("Add tasks first");
        return;
    }

    let hours = document.getElementById("hours").value;

    let priority = {
        High: 3,
        Medium: 2,
        Low: 1
    };

    tasks.sort((a, b) =>
        priority[b.priority] - priority[a.priority]
    );

    let total = hours * 60;
    let breaks = (tasks.length - 1) * 10;
    let duration = Math.floor((total - breaks) / tasks.length);

    let output = document.getElementById("studyPlan");

    output.innerHTML = "";

    tasks.forEach((item, index) => {

        output.innerHTML +=
        `<div class="task">
        <b>Session ${index + 1}</b><br>
        Task: ${item.task}<br>
        Duration: ${duration} minutes<br>
        Priority: ${item.priority}
        </div>`;

        if (index < tasks.length - 1) {
            output.innerHTML +=
            "<div class='task'>Break: 10 minutes</div>";
        }

    });

}

</script>

</body>
</html>
```

.

# SAMPLE INPUT

Tasks entered by the user:

1. Complete Python Programming Exercise – High Priority.
2. Prepare Digital Electronics Notes – Medium Priority.
3. Complete Laboratory Record – High Priority.
4. Revise Cloud Computing Concepts – Low Priority.

Available Study Time: **4 Hours**

# EXPECTED OUTPUT

The application displays the entered tasks and generates a study schedule based on priority and available time.



### Example Output:

| Session | Activity | Duration |
|---|---|---|
| 1 | Complete Python Programming Exercise | 52 min |
| Break | Short Break | 10 min |
| 2 | Complete Laboratory Record | 52 min |
| Break | Short Break | 10 min |
| 3 | Prepare Digital Electronics Notes | 52 min |
| Break | Short Break | 10 min |
| 4 | Revise Cloud Computing Concepts | 52 min |

**Productivity Tip:** Keep your phone away during focused study sessions.

# OUTPUT

<img width="864" height="1152" alt="image" src="https://github.com/user-attachments/assets/1281c689-7af4-4f5d-b244-b8e42d782824" />


# PERSONALIZATION AND PREFERENCE ADAPTATION

The assistant can be improved by considering user preferences such as:

- Preferred study duration.
- Frequently studied subjects.
- Preferred break duration.
- Difficult subjects.
- Preferred learning method.
- Most productive study time.

For example, if a student prefers 50-minute study sessions with 10-minute breaks, future prompts can include this preference.

# PROMPT PROGRESSION ANALYSIS

| Prompt Type | Information Provided | Output Quality |
|---|---|---|
| Basic Prompt | General study request | Basic |
| Context Prompt | Subjects and available time | Personalized |
| Advanced Prompt | Priorities, duration, and format | Structured |

# OBSERVATIONS

1. Simple prompts produce general responses.
2. Adding specific requirements improves the usefulness of the output.
3. Giving priorities helps arrange important activities first.
4. Defining available time helps create a practical schedule.
5. Specifying the output format makes responses easier to understand.
6. Advanced prompts generate more structured results.
7. User preferences can be included to improve future recommendations.

# ADVANTAGES

- Saves time in creating study schedules.
- Helps organize academic activities.
- Supports task prioritization.
- Provides personalized study plans.
- Uses natural language interaction.
- Demonstrates practical applications of prompt engineering.

# LIMITATIONS

- LLM responses depend on the clarity of prompts.
- Generated schedules may require manual verification.
- Actual reminders require calendar or notification integration.
- Preference memory requires storage or database support.
- The prototype does not directly connect to an LLM API.

# RESULT

A prompt-based Student Study Planner and Productivity Assistant was successfully designed. Different prompt techniques were explored, and a simple web-based prototype was developed to organize academic tasks and generate study schedules.

# CONCLUSION

The experiment demonstrated how Large Language Models and prompt engineering can be used to develop a personal productivity assistant. Different prompt designs were tested, starting from simple prompts and progressing to advanced prompts. The results showed that adding user context, priorities, and specific requirements improves the quality and usefulness of generated responses.

