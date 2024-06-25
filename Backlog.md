**In Progress**
- working on grobid, building the database and retrieval (Marc)
- working on output/debug logging (Vivan)
- working on conda install (Joshua)
- working on rerouting for more complex planned processes (Joshua)

**Backlog**
- improve [llm output parsing](https://python.langchain.com/v0.1/docs/modules/model_io/output_parsers/) (Nat):
  - pydantic: ensures typing of llm output
  - json parser: can format llm output
  - implement difflib to parse llm output that is multiple choice
- lets make some different latex templates for outputing information from BRAD and lets make a nice system for using the different temapltes.
- package to pypi and conda
- implement code that will produce a python script to run the analysis run in BRAD
- work on data visualization
- make some latex templates for different formats that BRAD can use when writing a report
- figure out how to get output returned when running a python code with BRAD
- figure out how to make more complicated reports
- figure out how to let BRAD reset its own configuration parameters?
- logging: (Vivan) make display and saving of output to the user and debugging information consistent across all files. Two functions below are in the `BRAD/log.py` file, and to standardize how information is displayed to the user, we need to replace `print()` statements with these functions. To do this, we need to:
    1. For all files in the library `BRAD/`, lets add the statement `from BRAD import log` at the top near the other `BRAD` import statements.
    2. For each `print()` statement in the file, we should replace the `print(<output>)` statements used for displaying debugging information with `log.debugLog(<output>, chatstatus=chatstatus)` statements. 
    3. For each `print()` statement in the file, we should replace the `print(<output>)` statements used for displaying output information to the user with `chatstatus = log.userOutput(<output>, chatstatus=chatstatus)` statements. 

```
    # BRAD/log.py lines 76-90
    def debugLog(output, chatstatus=None):
        """This function standardizes how debugging information is provided to the user"""
        logging.info(output) if chatstatus['config']['debug'] else None

    def userOutput(output, chatstatus=None):
        """This function standardizes how information is printed to the user and allows for logging"""
        print(output)
        if chatstatus['process']['output'] is None:
            chatstatus['process']['output'] = output
        else:
            chatstatus['process']['output'] += output
        return chatstatus
```