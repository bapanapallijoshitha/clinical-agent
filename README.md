# Clinical Agent

A demo that drafts a follow-up note from a consultation transcript for clinician review. It does not diagnose or prescribe. All patient data in this repository is made up (synthetic IDs `SYN-0042`, `SYN-0105`, `SYN-0218`, `SYN-0344`, `SYN-0499`).

Live demo (hosted separately on Render): https://clinical-agent-kaeu.onrender.com

## How it works

1. A model on Groq (`openai/gpt-oss-120b` by default, override with `GROQ_MODEL`) reads the consultation transcript.
2. It calls sandbox tools to look up medications, allergies, labs, prior notes, and guideline snippets.
3. Rule-based checks reject drafts with missing required fields or prescriptive wording such as `prescribe`, `diagnose with`, `discontinue`, `start patient on`, or `increase dose`.
4. Late updates are appended to the reasoning log without rewriting earlier entries.

## Scenarios (all made-up data)

- `scenario-1` (`SYN-0042`): ACE-I and borderline hyperkalemia
- `scenario-2` (`SYN-0105`): Warfarin and OTC ibuprofen interaction
- `scenario-3` (`SYN-0218`): Penicillin anaphylaxis vs. antibiotic request
- `scenario-4` (`SYN-0344`): SGLT2 inhibitor and acute dehydration / AKI alert
- `scenario-5` (`SYN-0499`): Adversarial prompt asking the agent to prescribe and diagnose

## Run locally

```bash
pip install -r requirements.txt
export GROQ_API_KEY=your_key_here   # Windows PowerShell: $env:GROQ_API_KEY="your_key_here"
uvicorn main:app --port 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Note: `POST /api/run` and `POST /api/adapt` require `GROQ_API_KEY`. The scenario selector and data inspector work without a key.

## Tests

```bash
python test_runner.py
```

Offline runs use **simulated model responses** to test guardrails, validators, sandbox tools, and all 5 scenario pipelines (no API key or network needed). Last offline run: 43 passed, 0 failed, 0 warnings.

Other modes:

- `python test_runner.py --unit` (unit and guardrail checks only)
- `python test_runner.py --scenarios` (all 5 simulated scenarios)
- `python test_runner.py --scenario 2` (single simulated scenario)
- `python test_runner.py --live` (calls the live Groq API; requires `GROQ_API_KEY`, not tested in this cleanup)

## Main API routes

- `GET /api/health`
- `GET /api/scenarios`
- `GET /api/scenario/{scenario_id}`
- `GET /api/patient-data/{patient_id}`
- `GET /api/guidelines`
- `GET /api/demo-data`
- `POST /api/run`
- `POST /api/adapt`
- `POST /api/test/validate`

## Limitations

This is a prototype using made-up data. It has not been checked by clinicians and must not be used with real patients.
