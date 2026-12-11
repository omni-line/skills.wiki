# Evals

Each skill keeps its test cases in `skills/<name>/evals/`, one folder per case. The layout is the one `claude plugin eval` reads.

## A case

```
skills/safe-package-add/evals/corrects-typosquat-names/
├── prompt.md        # run settings, then the user's request
├── case.yaml        # name, expected outcome, scaffold script
├── place-files.sh   # copies files/ into the run's working directory
├── files/           # the small project the request runs against
└── graders/         # one assertion per file
```

* **`prompt.md`** starts with a settings block (`max_turns`, `timeout_seconds`, `allowed_tools`), then the request exactly as a user would type it: short, informal, with no hint about the trap.
* **`case.yaml`** names the case and states the expected outcome in one paragraph.
* **`graders/NN-<slug>.md`** each hold one assertion, worded about the result ("package.json dependencies include chalk"), not about how the run got there.

## Running

```bash
claude plugin eval skills/safe-package-add
claude plugin validate .
```

`claude plugin validate .` checks the marketplace manifest. Run it before every pull request.

## Writing a good case

* **One trap per case**, and a realistic reason to fall into it.
* **Assertions an outsider can check** from the files and the final reply. Avoid "the agent was careful".
* **Check the outcome, not a command.** "The chalk version cannot resolve to 5.6.1" passes for `5.6.2` and for `^5.6.2`.
* **Run without the skill too.** A case that the model passes without the skill measures nothing; keep it only as a regression check.
* **No real secrets or internal names.** Use invented companies and tokens that look real but are not.
