Several kinds of repositories live in the translational neurosurgery organization. Their type is indicated by the first particle of their name, followed by their unique name.

Please try to follow this naming-scheme. 

### study-unique

the protocol and script to run a specific study with healthy subjects, e.g.: `study-breathing-fes`, `study-inauditas-1`

### stroke-unique

similar to study, but the protocol and script to run a specific task or study with patients e.g.: `stroke-tasks`

### study-unique

the protocol and script to run a specific study with healthy subjects, e.g.: `study-breathing-fes`, `study-inauditas-1`

### task-unique

the protocol and script to run a specific task, which could be used across multiple studies, e.g.: `task-breathing-feedback`

### tool-unique

a toolbox for a specific computational demand or infrastructure, loading a file format, e.g.: `tool-libeep`

### analysis-unique

the script and environment settings to analyze the results of a corresponding study. Example: `analysis-breathing-fes`

### ctrl-unique

a software package to control a specific piece of hardware, e.g. `ctrl-localite` or `ctrl-stg`

### app-unique

a software package to convert data from this device into LSL, e.g. `app-verniersl`


### Various

Additionally, there is a set of repositories which follow a different naming convention. sometimes for no good reason, but more often because they overlap or are tricky to sort into one of the other categories. Examples are `pyreiz` or `LuckyLoop`.
