# Assignment 12

**Name:** Hussein Jawad

## Files

| File | Problem |
|---|---|
| `Hussein_Jawad_HW12_Problem1.ipynb` / `.html` | Problem 1 (30%): the language-routing agents from `openai_agents.ipynb`, plus a **Synthesizer agent** that always replies very politely and a **Guardrail agent** (input guardrail) that blocks rude messages; both tested with rude comments |
| `Hussein_Jawad_HW12_Problem2.ipynb` / `.html` | Problem 2 (70%): the lecture's Boston–Lisbon travel planner - a **TripCoordinator** with three specialist agents (**FlightScout**, **StayScout**, **DayPlanner**) as tools, an exact cost-check tool, input/tool/output **guardrails**, and the recommended itinerary and plan |
| `requirements.txt` | Python packages |
| `.env.example` | template for the `.env` file with the OpenAI API key |

Both notebooks use the **OpenAI Agents SDK** (`pip install openai-agents`, imported as `agents`). The travel data in Problem 2 (flight and hotel quotes, museums, restaurants, travel times) is sample data written in the notebook; nothing is booked or charged.

## How to run them (Google Colab)

1. Make the folder `MyDrive/CSCI-E-89-1-Deep-Learning/HW12` in Google Drive. If it's somewhere else, change `PROJECT_DIR` in the notebooks.
2. Make a `.env` file in that folder, the same as in Assignments 10 and 11 (it's in `.gitignore`, so it is never committed):
   ```
   OPENAI_API_KEY=sk-...
   ```
3. Open the notebook in Colab. A CPU runtime is enough (all the models run on OpenAI's servers).
4. **Runtime → Run all**. The first cell installs `openai-agents`; the next one mounts Google Drive (Colab asks for permission) and moves into the HW12 folder.
5. **File → Download → Download .ipynb**.

Problem 1 makes about 25 model calls and Problem 2 about 20-40 (the coordinator, three specialists and the guardrail agent), so each notebook takes a few minutes.

### Troubleshooting

| Problem | Fix |
|---|---|
| `OPENAI_API_KEY not found` | The `.env` file is missing from the HW12 folder, or `PROJECT_DIR` points to another folder |
| `model_not_found` | Change `MODEL` (Step 1) to a model your OpenAI account can use |
| `MaxTurnsExceeded` in Problem 2 | Run Step 8 again; the agents' choices vary from run to run |
| `RuntimeError: No plan passed the checks` | The output guardrail rejected both attempts (it prints why); run Step 8 again |
