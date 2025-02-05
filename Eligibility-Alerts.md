Here is a flow chart that describes the logic of when to show an eligibility alert in the following two places:
- Applicant home page -> program cards -> eligibility tag
- Program overview page

```mermaid
flowchart TD
    A[Eligibilty alert] -->B{Does the program have an eligibility condition?}
    B -->|No| C[Don't show alert]
    B -->|Yes| D{Has the user answered the eligibility question in another application?} 
    D -->|No| E[Don't show alert]
    D -->|Yes| F{Is eligibility gating?}
    F -->|No| G{Is the user eligible?}
    F -->|Yes| H{Is the user eligible?}
    G -->|No| I[Don't show alert]
    G -->|Yes| J[Show positive alert]
    H -->|No| K[Show negative alert]
    H -->|Yes| L[Show positive alert]
```