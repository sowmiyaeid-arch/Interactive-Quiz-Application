Intern Id:CITS3203
[quiz.html](https://github.com/user-attachments/files/28868440/quiz.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Interactive Quiz Application</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #f4f4f4;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.quiz-container {
    background: white;
    width: 500px;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.2);
}

h1 {
    text-align: center;
}

#question {
    margin-bottom: 20px;
}

.btn {
    display: block;
    width: 100%;
    padding: 10px;
    margin: 8px 0;
    border: none;
    background: #007bff;
    color: white;
    cursor: pointer;
    border-radius: 5px;
    font-size: 16px;
}

.btn:hover {
    background: #0056b3;
}

.correct {
    background: green !important;
}

.wrong {
    background: red !important;
}

#nextBtn {
    display: none;
    margin-top: 15px;
    padding: 10px 20px;
    cursor: pointer;
}

.hide {
    display: none;
}
</style>
</head>
<body>

<div class="quiz-container">
    <h1>Interactive Quiz</h1>

    <div id="quiz">
        <h2 id="question"></h2>
        <div id="answer-buttons"></div>
        <button id="nextBtn">Next Question</button>
    </div>

    <div id="result" class="hide">
        <h2>Your Score: <span id="score"></span></h2>
        <button onclick="location.reload()">Restart Quiz</button>
    </div>
</div>

<script>
const questions = [
{
    question: "What does HTML stand for?",
    answers: [
        { text: "Hyper Text Markup Language", correct: true },
        { text: "High Text Machine Language", correct: false },
        { text: "Hyper Transfer Markup Language", correct: false },
        { text: "Home Tool Markup Language", correct: false }
    ]
},
{
    question: "Which language is used for styling web pages?",
    answers: [
        { text: "Python", correct: false },
        { text: "Java", correct: false },
        { text: "CSS", correct: true },
        { text: "C++", correct: false }
    ]
},
{
    question: "Which language is used to make web pages interactive?",
    answers: [
        { text: "HTML", correct: false },
        { text: "CSS", correct: false },
        { text: "JavaScript", correct: true },
        { text: "SQL", correct: false }
    ]
},
{
    question: "Which company developed Java?",
    answers: [
        { text: "Apple", correct: false },
        { text: "Microsoft", correct: false },
        { text: "Sun Microsystems", correct: true },
        { text: "Google", correct: false }
    ]
}
];

const questionElement = document.getElementById("question");
const answerButtons = document.getElementById("answer-buttons");
const nextButton = document.getElementById("nextBtn");

let currentQuestionIndex = 0;
let score = 0;

function startQuiz() {
    currentQuestionIndex = 0;
    score = 0;
    showQuestion();
}

function showQuestion() {
    resetState();
    let currentQuestion = questions[currentQuestionIndex];
    questionElement.innerText = currentQuestion.question;

    currentQuestion.answers.forEach(answer => {
        const button = document.createElement("button");
        button.innerText = answer.text;
        button.classList.add("btn");

        if (answer.correct) {
            button.dataset.correct = answer.correct;
        }

        button.addEventListener("click", selectAnswer);
        answerButtons.appendChild(button);
    });
}

function resetState() {
    nextButton.style.display = "none";

    while (answerButtons.firstChild) {
        answerButtons.removeChild(answerButtons.firstChild);
    }
}

function selectAnswer(e) {
    const selectedBtn = e.target;
    const correct = selectedBtn.dataset.correct === "true";

    if (correct) {
        score++;
        selectedBtn.classList.add("correct");
    } else {
        selectedBtn.classList.add("wrong");
    }

    Array.from(answerButtons.children).forEach(button => {
        if (button.dataset.correct === "true") {
            button.classList.add("correct");
        }
        button.disabled = true;
    });

    nextButton.style.display = "block";
}

nextButton.addEventListener("click", () => {
    currentQuestionIndex++;

    if (currentQuestionIndex < questions.length) {
        showQuestion();
    } else {
        document.getElementById("quiz").classList.add("hide");
        document.getElementById("result").classList.remove("hide");
        document.getElementById("score").innerText =
            score + " / " + questions.length;
    }
});

startQuiz();
</script>

</body>
</html>
<img width="1920" height="1080" alt="Screenshot (53)" src="https://github.com/user-attachments/assets/95a90eac-8eda-41d5-be80-2cb43532792f" />
<img width="1920" height="1080" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/97e396ef-a147-4f07-9874-73b19d9bf950" />
<img width="1920" height="1080" alt="Screenshot (50)" src="https://github.com/user-attachments/assets/6f717404-bbaa-47f5-b573-05341c09f752" />
<img width="1920" height="1080" alt="Screenshot (51)" src="https://github.com/user-attachments/assets/cc5543b9-9c4f-4d47-a6c7-6a269933647b" />
<img width="1920" height="1080" alt="Screenshot (52)" src="https://github.com/user-attachments/assets/4a0808cd-78d8-4011-9a4c-f7a70ce70c65" />
