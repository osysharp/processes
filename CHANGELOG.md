# Osysharp.Processes — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `CostOf(run)` → `run.Cost()`
  - `ForgetProcessRun(run)` → `run.Forget()`
  - `Lasting(…)` → `ProcessWords.Lasting(…)`
  - `NoteOnProcessRun(…)` → `ProcessRun.Relay(…)`
  - `ProcessRunAbout(…)` → `ProcessRun.ForItem(…)`
  - `ProcessRunOf(…)` → `ProcessRunView.Read(…)`
  - `ProcessRunsNow(…)` → `ProcessBoard.Now(…)`
  - `RemoveProcessBudget(…)` → `ProcessBudget.TakeOff(…)`
  - `RetellProcessLines(…)` → `ProcessNote.Retell(…)`
  - `SetProcessBudget(…)` → `ProcessBudget.Set(…)`
  - `SetRunBudget(run, …)` → `run.SetSpendLimit(…)`
  - `StateLabelOf(…)` → `ProcessWords.StateLabel(…)`
  - `TellOfStuckRuns(…)` → `ProcessRun.TellOfStuck(…)`
- What a process says about its own run moves from the class `Processes`, which was named like the package, to `ThisRun`:
  - `Processes.Note(…)` → `ThisRun.Note(…)`
  - `Processes.Waiting(…)` → `ThisRun.Waiting(…)`
  - `Processes.Done(…)` → `ThisRun.Done(…)`
  - `Processes.Problem(…)` → `ThisRun.Problem(…)`
  - `Processes.Here()` → `ThisRun.RowId()`
- No longer public, so a project cannot call them: `IsLongProcess(…)`, `Moment(…)`, `Money(…)`, `PictureTransitions(…)`,
  `ProcessOf(…)`, `RunBudgetOf(…)`, `RunPageOf(…)`, `RunSpend(…)`, `RunSpendWithStarted(…)`, `TallPictureHeight(…)`,
  `WaysOutOfAnyState(…)`, `Worded(…)`, and the components `ProcessRunWatch` and `ProcessRunsWatch`. They are the package's own
  now, homed on `ProcessRun`, `ProcessBase`, `ProcessWords` and `ProcessLook`; a run's cost is read with `run.Cost()`.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Processes@2;`, then the calls above.
