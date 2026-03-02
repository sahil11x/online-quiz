# online-quiz
quiz = [
    {
        "q_no": 1,
        "question": "What is the capital of India?",
        "a": "Mumbai",
        "b": "New Delhi",
        "c": "Kolkata",
        "d": "Chennai",
        "answer": "b"
    },
    {
        "q_no": 2,
        "question": "Which keyword is used to define a function in Python?",
        "a": "func",
        "b": "define",
        "c": "def",
        "d": "function",
        "answer": "c"
    },
    {
        "q_no": 3,
        "question": "What is the output of 5 * 2?",
        "a": "7",
        "b": "10",
        "c": "12",
        "d": "15",
        "answer": "b"
    },
    {
        "q_no": 4,
        "question": "Which data type stores multiple values in Python?",
        "a": "int",
        "b": "float",
        "c": "list",
        "d": "char",
        "answer": "c"
    },
    {
        "q_no": 5,
        "question": "Who is known as the father of computers?",
        "a": "Alan Turing",
        "b": "Charles Babbage",
        "c": "Bill Gates",
        "d": "Steve Jobs",
        "answer": "b"
    },
    {
        "q_no": 6,
        "question": "Which symbol is used for comments in Python?",
        "a": "//",
        "b": "#",
        "c": "/* */",
        "d": "<!-- -->",
        "answer": "b"
    },
    {
        "q_no": 7,
        "question": "Which operator is used for exponentiation in Python?",
        "a": "^",
        "b": "**",
        "c": "//",
        "d": "%",
        "answer": "b"
    },
    {
        "q_no": 8,
        "question": "What does CPU stand for?",
        "a": "Central Processing Unit",
        "b": "Computer Personal Unit",
        "c": "Central Program Unit",
        "d": "Control Processing Unit",
        "answer": "a"
    },
    {
        "q_no": 9,
        "question": "Which loop is used when the number of iterations is known?",
        "a": "while",
        "b": "do-while",
        "c": "for",
        "d": "infinite",
        "answer": "c"
    },
    {
        "q_no": 10,
        "question": "Which company manages Python development?",
        "a": "Google",
        "b": "Microsoft",
        "c": "Python Software Foundation",
        "d": "Apple",
        "answer": "c"
    }
]

score = 0

for q in quiz:
    print(f"\nQ{q['q_no']}. {q['question']}")
    print("a)", q["a"])
    print("b)", q["b"])
    print("c)", q["c"])
    print("d)", q["d"])
    print("answer",q["answer"])
