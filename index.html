import streamlit as st
import matplotlib.pyplot as plt
import numpy as np

st.set_page_config(
    page_title="Hockey World",
    page_icon="🏑",
    layout="wide"
)

st.title("🏑 HOCKEY WORLD")
st.write("Learn Hockey | Explore Strategies | Discover IKS")

st.sidebar.title("Hockey World")
section = st.sidebar.radio(
    "Choose a section",
    [
        "Home",
        "Explore Hockey",
        "Play Challenges",
        "Tactical Arena",
        "Heatmap & Analytics",
        "IKS Knowledge"
    ]
)

# HOME
if section == "Home":
    st.header("Welcome to Hockey World!")
    st.write(
        "An interactive platform to learn hockey, "
        "understand team strategies and explore Indian knowledge."
    )

    st.subheader("Explore Our Features")

    features = [
        "🏑 Explore Hockey Equipment",
        "🎯 Play Challenges",
        "📋 Tactical Arena",
        "🔥 Heatmap & Analytics",
        "📚 IKS Knowledge"
    ]

    for feature in features:
        st.info(feature)


# EXPLORE HOCKEY
elif section == "Explore Hockey":
    st.header("🏑 Explore Hockey Equipment")
    st.write("Select an item to learn about it.")

    equipment = {
        "Hockey Stick":
            "Used to control, pass and hit the hockey ball.",
        "Helmet":
            "Protects the player's head.",
        "Shin Guards":
            "Protect the lower legs.",
        "Hockey Shoes":
            "Provide grip and support while playing.",
        "Jersey":
            "The uniform worn by team players.",
        "Hockey Ball":
            "The ball used during a hockey match."
    }

    selected = st.selectbox(
        "Choose equipment",
        list(equipment.keys())
    )

    st.success(equipment[selected])


# PLAY CHALLENGES
elif section == "Play Challenges":
    st.header("🎯 Hockey Quiz")

    questions = [
        {
            "question": "Which equipment is used to hit the ball?",
            "options": ["Helmet", "Hockey Stick", "Shoes"],
            "answer": "Hockey Stick"
        },
        {
            "question": "Which equipment protects the head?",
            "options": ["Helmet", "Jersey", "Shin Guards"],
            "answer": "Helmet"
        },
        {
            "question": "What is the main objective of hockey?",
            "options": [
                "Score goals",
                "Catch the ball",
                "Throw the ball by hand"
            ],
            "answer": "Score goals"
        }
    ]

    answers = []

    for i, q in enumerate(questions):
        st.subheader(f"Question {i + 1}")
        st.write(q["question"])

        answer = st.radio(
            "Select your answer:",
            q["options"],
            key=f"question_{i}"
        )
        answers.append(answer)

    if st.button("Submit Quiz"):
        score = 0

        for i, q in enumerate(questions):
            if answers[i] == q["answer"]:
                score += 1

        st.success(f"Your Score: {score}/{len(questions)}")


# TACTICAL ARENA
elif section == "Tactical Arena":
    st.header("📋 Hockey Tactical Board")
    st.write("Explore different team formation templates.")

    formation = st.selectbox(
        "Choose a formation",
        ["Chakra Formation", "Makara Formation"]
    )

    if formation == "Chakra Formation":
        positions = [
            (50, 85), (25, 65), (50, 65),
            (75, 65), (35, 40), (65, 40),
            (50, 15)
        ]
    else:
        positions = [
            (50, 85), (35, 70), (65, 70),
            (25, 50), (50, 50), (75, 50),
            (50, 15)
        ]

    fig, ax = plt.subplots(figsize=(8, 5))

    ax.set_xlim(0, 100)
    ax.set_ylim(0, 100)

    ax.set_facecolor("#d9efd9")

    ax.plot([0, 100, 100, 0, 0],
            [0, 0, 100, 100, 0], color="black")

    ax.axhline(50, color="white")
    ax.axvline(50, color="white")

    for i, (x, y) in enumerate(positions):
        ax.scatter(x, y, s=300, color="blue")
        ax.text(x, y, str(i + 1),
                color="white",
                ha="center",
                va="center")

    ax.set_title(formation)
    st.pyplot(fig)

    st.info(
        "These are conceptual tactical templates inspired by "
        "the formation ideas in the project brief, not verified "
        "historical hockey formations."
    )


# HEATMAP
elif section == "Heatmap & Analytics":
    st.header("🔥 Hockey Heatmap")
    st.write("Sample player activity zones on the field.")

    # Demonstration movement data, not live tracking
    movement = np.array([
        [20, 25], [25, 30], [30, 35],
        [45, 50], [50, 55], [55, 60],
        [70, 65], [75, 70], [80, 75],
        [45, 45], [50, 50], [55, 55],
        [25, 30], [30, 35], [35, 40]
    ])

    fig, ax = plt.subplots(figsize=(8, 5))

    heat = ax.hist2d(
        movement[:, 0],
        movement[:, 1],
        bins=10,
        range=[[0, 100], [0, 100]],
        cmap="coolwarm"
    )

    ax.set_xlim(0, 100)
    ax.set_ylim(0, 100)
    ax.set_title("Player Activity Heatmap")
    ax.set_xlabel("Field Length")
    ax.set_ylabel("Field Width")

    fig.colorbar(heat[3], ax=ax, label="Activity")

    st.pyplot(fig)

    st.caption(
        "This is sample movement data for demonstration. "
        "It does not represent live player tracking."
    )

    st.write("🔴 Red: Higher activity")
    st.write("🟡 Yellow: Medium activity")
    st.write("🔵 Blue: Lower activity")


# IKS KNOWLEDGE
elif section == "IKS Knowledge":
    st.header("📚 Indian Knowledge System")

    st.subheader("1. Vyuha")
    st.write(
        "Vyuha refers to strategic arrangements or formations. "
        "The project explores Chakra and Makara as tactical templates."
    )

    st.subheader("2. Chakra Formation")
    st.write(
        "A circular-style arrangement that can be used "
        "as a conceptual team formation template."
    )

    st.subheader("3. Makara Formation")
    st.write(
        "A formation-inspired arrangement that can be "
        "explored as another tactical template."
    )

    st.subheader("4. Arthashastra and Mandala Concept")
    st.write(
        "The project uses the Mandala concept as an analogy "
        "for understanding spacing between teammates and opponents."
    )

    st.info(
        "These are conceptual connections for the project. "
        "They should not be presented as proof that ancient texts "
        "described modern hockey tactics."
    )

st.sidebar.markdown("---")
st.sidebar.write("Made by Team Hockey World 🏑")
