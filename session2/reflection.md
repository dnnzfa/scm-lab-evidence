# Session 2 Reflection

## Q1: How do Issues and pull requests together support change control?
An Issue documents why a change is needed along with its expected result and acceptance criteria, giving every change a clear reason before work begins. A pull request proposes the actual branch changes, hosts the review discussion, and links back to the Issue (such as with Closes #1). Together they create an auditable trail from request to review to merge and issue closure.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict in Part 4 happened because branch-a and branch-b diverged from the same base commit and modified the exact same line in session2/conflict-demo.md to different deployment targets (staging vs. production), so Git could not automatically decide which change to keep when merging into main. A team can reduce such conflicts by keeping branches short-lived, pulling main frequently into active branches, and coordinating edits to shared files or configuration lines.   

## Q3: What would be lost if people merged straight into main without a pull request?
Merging straight into main without a pull request removes the focused diff view and peer-review check where mistakes, missing acceptance criteria, or sensitive data can be caught early. It also weakens context around why a change was made and how it ties back to an Issue. Over time, main becomes harder to trust and trace during maintenance and releases.