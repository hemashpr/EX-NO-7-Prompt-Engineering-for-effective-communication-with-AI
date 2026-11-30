# EX-NO-7-Prompt-Engineering-for-effective-communication-with-AI

## AIM

The main purpose of prompt engineering is to guide artificial intelligence models to produce accurate, relevant, and useful outputs by designing clear and structured instructions. Prompt engineering is the process of structuring an instruction so an AI model gives an accurate and useful response.

### GOALS OF PROMPT ENGINEERING

- **Improve Accuracy:** Reduce errors and wrong facts (hallucinations) by giving the AI precise context and rules.
- **Control Tone and Format:** Ensure the AI replies in a specific style, length, or layout (like bullet points, JSON code, or a friendly voice).
- **Handle Complex Tasks:** Break hard problems into smaller steps using methods like chain-of-thought reasoning.
- **Bridge Vague Inputs:** Help everyday user requests turn into structured, actionable commands that an AI application can actually process.

## PROMPTING TECHNIQUES

### 1. Zero-Shot Prompting

You give the AI a direct task or question with no background examples, relying entirely on its pre-trained knowledge.

**Example prompt:** “Summarize this article in three bullet points.”

### 2. Few-Shot Prompting

You provide a small number of input-output examples inside the prompt to teach the AI the exact pattern, tone, or style you want. One-shot uses a single example, while multi-shot uses several.

**Example prompt:** “Here are two examples of friendly email replies. Write a third reply in the same style.”

### 3. Chain-of-Thought (CoT) Prompting

You ask the model to break down complex reasoning into intermediate steps before giving a final answer, which can help with math or logic. The sample below gives a concise solution outline and answer.

**Example prompt:** “Solve this math problem and show the key calculation steps.”

### 4. Role-Based Prompting

You assign the AI a specific persona, job title, or perspective to control its expertise, tone, and vocabulary.

**Example prompt:** “Act as an experienced financial advisor.”

### 5. Instruction-Based Prompting

You use clear, explicit commands with action verbs to outline constraints, formats, and rules without needing examples.

**Example prompt:** “Write a product description under 50 words using a professional tone.”

### ESSENTIAL PROMPT TECHNIQUES

- **Context Framing:** Set clear roles, target audiences, specific tones, and exact output formats.
- **Advanced Prompting:** Apply few-shot learning with examples and request a concise solution outline for complex tasks.
- **Parameter Tuning:** Adjust model settings like temperature and top-p values to control creativity and predictability.

## PRACTICE PROMPTS AND SAMPLE OUTPUTS

The following sample prompts and outputs demonstrate the stated goals of prompt engineering. Outputs are illustrative examples for this experiment.

### Output 1: Improve Accuracy

**Prompt:**

“Answer the question using only the information given. If the information is missing, say ‘Not specified’. Do not guess. Question: What is the application deadline? Information: The college accepts applications through its admission portal. The deadline is not mentioned.”

**Output:**

“Not specified. The information provided does not state the application deadline. Please check the official admission notice.”

**Goal demonstrated:** The prompt limits the answer to supplied information and prevents an unsupported date from being invented.

![Output 1: Improve accuracy](images/output-1-accuracy.svg)

### Output 2: Control Tone and Format

**Prompt:**

“Explain what prompt engineering is to a beginner. Use a friendly tone and exactly three bullet points. Keep each bullet to one sentence.”

**Output:**

- Prompt engineering means writing clear instructions to help an AI understand what you need.
- A specific prompt can guide the AI's answer, tone and format.
- Adding useful context and constraints can make the response more relevant.

**Goal demonstrated:** The prompt controls audience, tone, format and length.

![Output 2: Control tone and format](images/output-2-tone-format.svg)

### Output 3: Handle a Complex Task

**Prompt:**

“Calculate the total cost of 3 notebooks at ₹40 each and 2 pens at ₹15 each. Show the calculation briefly and give the final total.”

**Output:**

- Notebooks: 3 × ₹40 = ₹120
- Pens: 2 × ₹15 = ₹30
- Total: ₹120 + ₹30 = **₹150**

**Goal demonstrated:** The task is separated into smaller calculations before presenting the final result.

![Output 3: Handle a complex task](images/output-3-complex-task.svg)

### Output 4: Bridge a Vague Input

**Prompt:**

“Turn this vague request into a clear actionable prompt: ‘Help me study better.’ Include a goal, time limit, actions and output format.”

**Output:**

“Create a 7-day study plan for [subject]. I can study for 2 hours each day. Divide each session into focused study, practice questions and revision. Include a daily checklist and a short review at the end of each day.”

**Goal demonstrated:** A broad request is converted into a structured instruction with clear constraints.

![Output 4: Bridge a vague input](images/output-4-vague-input.svg)

### Output 5: Few-Shot Prompting

**Prompt:**

“Classify each message as either REQUEST or THANKS.

Example:
Message: ‘Could you send me the notes?’
Label: REQUEST

Message: ‘Thank you for helping.’
Label: THANKS

Now classify:
Message: ‘Please explain the second question.’
Label:”

**Output:**

“REQUEST”

**Goal demonstrated:** The example teaches the model the expected input-output pattern.

![Output 5: Few-shot prompting](images/output-5-few-shot.svg)

### Output 6: Role-Based Prompting

**Prompt:**

“Act as a patient school teacher. Explain the meaning of a variable in Python to a beginner in two sentences.”

**Output:**

“A variable is a name used to store a value in a program. For example, `age = 18` stores the number 18 under the name `age`.”

**Goal demonstrated:** The assigned role guides the explanation toward a beginner-friendly teaching style.

![Output 6: Role-based prompting](images/output-6-role-based.svg)

## APPLICATION PROMPTS

### 1. Travel Guide

**Prompt:** “Act as a travel guide. I am in Istanbul/Beyoğlu and want to visit only museums. Suggest museums close to this area.”

**Sample output:**

“Choose museums that match your interests and check their official websites for current opening days, ticket prices and access information before visiting. Organize the visit by location to reduce travel time.”

![Application output 1: Travel guide](images/application-1-travel.svg)

### 2. Email Marketing

**Prompt:** “Write an email for a student productivity app aimed at university students who struggle to organize assignments. Encourage them to try the app.”

**Sample output:**

**Subject: Make your assignment deadlines easier to manage**

Hi,

Keeping track of lectures, assignments and deadlines can be difficult when everything is happening at once.

Our student planner helps you organize tasks, set reminders and see what needs your attention next.

Start planning your week today and make your workload easier to manage.

Try the student planner now.

Best,  
The Student Planner Team

![Application output 2: Email marketing](images/application-2-email.svg)

### 3. Storytelling

**Prompt:** “Act as a storyteller. Write an engaging short story about perseverance.”

**Sample output:**

**The Last Practice**

Every evening, Arun returned to the empty school ground to practice his throws. The first week, the ball barely reached the boundary. The second week, it struck the fence. Some classmates laughed and told him to stop wasting his time.

He kept practicing.

On the day of the match, his team needed one final run. Arun stepped forward, remembered every evening on the ground, and hit the ball past the fielders.

His team won, but Arun remembered something more important: progress had begun long before anyone applauded.

![Application output 3: Storytelling](images/application-3-story.svg)

## CORE TAKEAWAYS

- **Clarity matters:** Specific instructions and explicit constraints prevent vague or off-target responses.
- **Cost-effective optimization:** Adjusting prompts is a fast and inexpensive way to improve output quality without retraining models.
- **Advanced techniques:** Methods such as examples, role assignments and structured solution requests help guide responses.

## CONCLUSION

Prompt engineering serves as a communication bridge between human intent and machine understanding. It can improve the accuracy, relevance, tone and structure of AI outputs when the prompt provides clear context and constraints. The experiment demonstrates zero-shot, few-shot, role-based and instruction-based prompting, along with structured problem solving and the conversion of vague requests into actionable instructions.
