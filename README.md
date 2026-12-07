# Assignment 12

**Name:** Hussein Jawad

## Files

| File | Problem |
|---|---|
| `Hussein_Jawad_HW12_Problem1.ipynb` / `.html` | Problem 1 (30%): the language-routing agents from `openai_agents.ipynb`, plus a **Synthesizer agent** (the SDK's synthesizer pattern: a second run on `result.to_input_list()`) that always replies very politely, and a **Guardrail agent** (the lecture's input guardrail) that blocks rude messages; both tested with rude comments |
| `Hussein_Jawad_HW12_Problem2.ipynb` / `.html` | Problem 2 (70%): the lecture's Boston–Lisbon travel planner, built with the lecture's code - a **TripCoordinator** with four specialist agents (**FlightScout**, **StayScout**, **DayPlanner**, **BudgetAuditor**) as tools, the lecture's `validate_cost` budget check, input/tool/output **guardrails**, and the recommended itinerary and plan |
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

Problem 1 makes about 40 model calls (triage, language agent, Synthesizer and guardrail agent for each test message) and Problem 2 about 30-50 (the coordinator, four specialists and the guardrail agent, for the first plan and the revision), so each notebook takes a few minutes.

### Troubleshooting

| Problem | Fix |
|---|---|
| The install cell prints pip dependency-conflict warnings | Usually harmless: `openai-agents` upgrades a few packages Colab already has. Carry on |
| Colab asks to restart the session after the install | **Runtime → Restart session**, then **Runtime → Run all** again (the install is quick the second time) |
| `No file named .env in /content/drive/MyDrive/...` | Look at the `env files` line printed by the cell before: the file may be called `.env.txt`, `Copy of .env` or `.env.gdoc` (a Google Doc is not a text file). Upload a plain-text file named exactly `.env` (e.g. the one from your HW11 folder) |
| `No OPENAI_API_KEY line in .env; names found: [...]` | The file is there but the key line is named differently (the names in the file are listed). Make the line `OPENAI_API_KEY=sk-...` |
| `model_not_found` | Change `MODEL` (Problem 1) or `TRAVEL_MODEL` (Problem 2) in Step 1 to a model your OpenAI account can use |
| `MaxTurnsExceeded` in Problem 2 | Run Step 9 again; the agents' choices vary from run to run |
| `RuntimeError: No plan passed the output guardrail` in Problem 2 | The output guardrail rejected both attempts (Step 9 prints why); run Step 9 again |
