# Classroom · Question & Student Picker

A focused Streamlit teaching tool: **select a question → assign a student → discuss → mark its status → continue**.

## Launch

Use Python 3.10 or later. From `practice-2-streamlit-app/`:

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python -m streamlit run app.py --theme.base=light --theme.primaryColor='#157a76'
```

Open the local URL printed by Streamlit (normally `http://localhost:8501`). On Windows, activate the environment with `.venv\Scripts\activate`.

You can launch from any working directory using the absolute path to `app.py`. All data and asset paths resolve relative to that entry point. No model-training dependencies, datasets, API keys, or external services are required. Fonts fall back to locally available system fonts.

## Classroom workflow

1. Select a **Student Group** and **Question Set** in Teacher Mode. The first question gets a student automatically.
2. Discuss the large question. Use **Show Next Hint**, **Show All Hints**, or **Show Suggested Answers** when useful. Answers can be hidden again independently of hints.
3. **Mark as Answered** or **Mark as Skipped**, then select **Next Question**. Marking a status does not advance automatically.
4. Use **Previous Question** to follow the actual navigation history, including random questions and overview jumps. Displaying a different question, including a revisit, assigns a new student and hides all discussion support.
5. **Pick Another Student** changes only the assignment. **Mark as Absent** excludes the current student and replaces them without moving the question. Restore them under **Attendance & Participation → Absent Students**.
6. Switch to **Presentation Mode** for larger text and fewer controls. The mode switch, primary navigation, student reassignment, and discussion support remain available. Return to Teacher Mode to manage settings, statuses, or attendance.

Where browser iframe permissions allow, **Space** advances, **R** reassigns, and **H** reveals the next hint. Shortcuts ignore typing fields, editable text, open select menus, modifier keys, and held keys. Space retains its normal behavior on a focused button. Visible buttons remain available in all browsers.

### Selection behavior

- **Sequential** is the default question mode. Next follows file order and stops at the final question. Previous follows history, which may differ from numerical order after a jump.
- **Random Question** makes a random draw in either question mode. In Random mode, Next also makes a random draw.
- **Avoid Repeated Questions** is enabled by default and applies to both random controls. Every displayed question is removed from automatic random draws, even if it is still unmarked. Exhausting the pool keeps the current question and student in place. Previous and Question Overview deliberately allow revisits. With repeats enabled, a random draw may revisit any earlier question; it avoids the current question. A one-question set has no alternate random question.
- **Balanced Random**, the default student strategy, shuffles eligible students and gives everyone a turn before starting a new shuffled cycle. Reassignment draws also consume a turn. With consecutive avoidance enabled, the first student of a new cycle differs from the previous one whenever possible.
- **Fully Random** draws from all eligible students each time. Consecutive avoidance excludes the last assigned student when another is available. **Pick Another Student** always requests a different eligible student, independently of this setting.
- With one eligible student, new question displays can reuse that student; Pick Another Student is disabled. With nobody eligible, the question remains visible and attendance controls allow restoring students. Restoring the first eligible student assigns them automatically.
- Restored or newly added students join the remaining balanced cycle. Absence changes never alter the source JSON.
- Participation counts measure **assignments**, including reassignments, revisits, and assignments later marked absent. They do not measure answered questions. Attendance and counts are kept separately per student-group file while switching between groups.
- **Restart Session** resets question history, displayed-question tracking, statuses, and discussion support. It retains the selected files, selection settings, absences, and participation counts, and assigns a student to the fresh first question.

The three status labels are **Not Visited**, **Answered**, and **Skipped**. Not Visited is the initial/unmarked status; displaying a question does not automatically declare it answered or skipped. The overview separately records whether it has been displayed. The progress bar measures answered plus skipped questions; the displayed counter measures navigation progress.

## Add student groups

Place a UTF-8 JSON file in `data/students/`. Its filename becomes the dropdown label; underscores and hyphens become spaces. Every record must contain **only** `student_id` and `name`, both nonempty strings. IDs must be unique within a group. Keep IDs quoted to preserve leading zeros.

```json
[
  {"student_id": "001", "name": "Alex Chen"},
  {"student_id": "002", "name": "Sam Lee"}
]
```

The supplied `master_2026.json` contains the original 23 students with their IDs and names, including the Chinese characters and original spacing.

## Add question sets

Prefer `data/questions/your_topic.json`. Valid question files placed directly in `data/` or the app folder are also discovered. Discovery is not recursive. Student records and unrelated valid JSON in the fallback directories are ignored. Duplicate filenames in different directories remain separate choices; each selected file's relative path appears beneath the dropdown.

A question set is a nonempty array, or an object containing only a `questions` array. Each question has `question` and may have `hints`, `suggested_answers`, and `difficulty`. No other metadata fields are supported. Hints and answers are arrays of nonempty strings; difficulty, when provided, is exactly `Easy`, `Medium`, or `Hard`.

```json
[
  {
    "question": "Why clear gradients before the next backward pass?",
    "hints": ["Think about how PyTorch stores gradients.", "What does accumulation mean?"],
    "suggested_answers": ["PyTorch accumulates gradients; clearing prevents unintended reuse of earlier batches."],
    "difficulty": "Medium"
  },
  {"question": "Explain one useful test for a model's predictions."}
]
```

Question text, hints, and answers support Streamlit Markdown, including inline code, fenced code blocks, and mathematical notation. Suggested answers are indicative discussion materials, not an exhaustive marking scheme. Keep prompts short for projection; long prompts and arbitrary set sizes are supported through scrolling and a searchable jump control.

All JSON is re-read on **every rerun**. Add or edit a file, then click **Refresh Data** or use Streamlit's Rerun command. No cache clearing is required. Editing the selected question set resets its progression so old indices cannot refer to changed questions. A roster edit preserves attendance and counts for retained IDs; names update without redrawing a valid current student. Removed students are discarded from that group's session state. A deleted or invalid selected file falls back to the first valid available file. Malformed JSON, missing folders, empty arrays, duplicate student IDs, and invalid schemas produce Data Notices while other valid files remain usable.

## Included question set

The supplied set contains 20 short oral-discussion questions about Python packaging, mostly Easy or Medium, designed as accessible master's-level checks requiring explanation or application rather than lengthy derivations.

| JSON file | Source material in `session-6/` |
| --- | --- |
| `packaging.json` | `practice-1-python-packaging.md` and the `simple_nn_utseus` package built in practice 1 |

The app does not import training scripts or start model training.

## Tests

From `practice-2-streamlit-app/`, with the virtual environment active:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest tests -q
```

Tests cover data discovery and validation, all 23 students and the packaging question set, history and random exhaustion, repeat settings, statuses, balanced cycles, absences and restoration, and session coordination. Domain tests use deterministic random generators.

## Structure

```text
practice-2-streamlit-app/
├── app.py                       # Streamlit entry point
├── README.md
├── requirements.txt
├── requirements-dev.txt
├── classroom/
│   ├── models.py                # Domain objects and schema validation
│   ├── data.py                  # Uncached JSON discovery/loading
│   ├── questions.py             # Navigation, displayed pool, and statuses
│   ├── students.py              # Selection cycles, counts, and attendance
│   ├── session.py               # Workflow coordination across reruns
│   ├── ui.py                    # Teacher/presentation components
│   └── assets/
│       ├── styles.css
│       └── shortcuts.html
├── data/
│   ├── students/master_2026.json
│   └── questions/packaging.json  # Packaging question set; 20 questions
└── tests/
    ├── conftest.py
    ├── test_data.py
    ├── test_questions.py
    ├── test_students.py
    └── test_session.py
```

The controller, navigation, and student selectors live in `st.session_state`; passive reruns and settings/material toggles do not draw a new question or student. Attendance and participation are intentionally session-only: there is no database, export, recovery, or persistent history. Restarting the app or losing the Streamlit session discards them.
