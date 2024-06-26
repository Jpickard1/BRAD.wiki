**In Progress**
- working on grobid, building the database and retrieval (Marc)
- working on output/debug logging (Vivan)
- working on conda install (Joshua)
- working on rerouting for more complex planned processes (Joshua)

**Backlog**
- improve [llm output parsing](https://python.langchain.com/v0.1/docs/modules/model_io/output_parsers/) (Nat?):
  - pydantic: ensures typing of llm output
  - json parser: can format llm output
  - implement difflib to parse llm output that is multiple choice
- lets make some different latex templates for outputing information from BRAD and lets make a nice system for using the different temapltes (Vivan).
- package to pypi and conda (Joshua)
- implement code that will produce a python script to run the analysis run in BRAD
- work on data visualization
- how can we turn BRAD off mid chat and then turn BRAD back on for the same chat?
- put planner call into the planner module
- figure out how to get output returned when running a python code with BRAD
- figure out how to make more complicated/better reports
- figure out how to let BRAD reset its own configuration parameters?
