**In Progress**
- working on conda install (stable-conda-env branch. JP built the environment.yml file CS and Vivan are trying to install it)
- fix the bug in the complicated router nonsense (ROUTING-DEBUG-CONDITIONALS branch, Joshua, will double check today, I think it is working)
- clean up the scraping code (Marc, MAC-RAG branch)
- comment RAG codes (Marc, MAC-RAG branch?)
- logging all llm calls (Nat, LOGGING branch?)
- pypi upload without dependencies (JP will do on conda-env-stable branch)

**Backlog of items for BRAD Code Base**
- improve [llm output parsing](https://python.langchain.com/v0.1/docs/modules/model_io/output_parsers/) (Nat?):
  - pydantic: ensures typing of llm output
  - json parser: can format llm output
  - implement difflib to parse llm output that is multiple choice
- implement code that will produce a python script to run the analysis run in BRAD
- work on data visualization
- how can we turn BRAD off mid chat and then turn BRAD back on for the same chat?
- put planner call into the planner module
- get output returned when running a matlab/python code with BRAD
- make more complicated/better reports
- add images to BRAD retrieval

**Backlog of code to write that will work with BRAD**
- [Hardwired Genome python codes](https://github.com/Jpickard1/HardwiredGenome-Python) (Joshua + Yuchen)
- can we write some code to make it do basic machine learning problems?
- make Nicks code for system identification runnable with BRAD

**Done for no**
- working on grobid, building the database and retrieval (Marc)
- working on output/debug logging (Vivan)
- working on rerouting for more complex planned processes (Joshua)
- lets make some different latex templates for outputing information from BRAD and lets make a nice system for using the different temapltes (Vivan).
