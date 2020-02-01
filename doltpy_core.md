# Objects


## Dolt
The Dolt object provides an interface for interacting with a Dolt data repository stored on the local machine.
doltpy interacts with Dolt by calling dolt commands using python's subprocess package, or directly using the
[mysql.connector](https://dev.mysql.com/doc/connector-python/en/) package after Dolt's SQL server has been
started.

### Member Functions
 * \_\_init\_\_(self, repo_dir) - Initializes a Dolt instance with a directory where a dolt data repository lives, or will be initialized.
 * init_new_repo(self) - Initializes a new Dolt data repository directory this instance was initialized with.
 * clone(self, repo) - Clones data into the Dolt data repository directory this instance was initialized with.
 * get_branch_list(self) - Gets the list of branches for the Dolt data repository.
 * get_current_branch(self) - Returns the name of the current branch.
 * create_branch(self, branch_name, commit_ref=None) - Creates a new branch.  If commit_ref is provided the new branch will use this as it's start point.
 * checkout(self, branch_name) - Changes the active branch.
 * config(self, is_global, user_name, user_email) - Sets the Dolt user.name and user.email values in either the global Dolt config, or the config local to this repository. 
 * repo_is_clean(self) - Returns true if there are no changes that haven't already been added to the next staged commit. False otherwise.
 * get_dirty_tables(self) -> Tuple[Mapping[str, bool], Mapping[str, bool]] - Returns a map of new tables, and a map of modified tables.
 * get_existing_tables(self) -> List[str] - Returns a list of the existing tables in the Dolt data repository.
 * add_table_to_next_commit(self, table_name) - Stages a table to be committed in the next Dolt commit.
 * commit(self, commit_message) - Commits all staged tables to the active branch.
 * get_commits(self) -> List[DoltCommitSummary] - Returns the commit log as a list of DoltCommitSummary objects.
 * get_last_commit_time(self) - Returns the last commit time of the most recent commit of the current branch.
 * get_remote_list(self) - Returns the list of remotes for the Dolt data repository.
 * push(self, remote: str, branch: str) - Pushes the given branch to the given remote.
 * clean_local(self) - Tries to reset all modifications, and delete any new tables to return the repo to it's previous state.
 * start_server(self) - Starts a SQL Server.
 * stop_server(self) - Stops the SQL Server.
 * query_server(self, query) - Uses [mysql.connector](https://dev.mysql.com/doc/connector-python/en/) package to execute a query and get back a cursor to get results.
 * pandas_read_sql(self, query) - Executes a query using pandas and reads the result into a pandas DataFrame.
 * read_table(self, table_name: str, delimiter: str = ',') -> pd.DataFrame - Reads the contents of a table into a pandas DataFrame.
 * import_df(self, table_name: str data: pd.DataFrame, primary_keys: List[str], import_mode: str = CREATE):
 * bulk_import(self, table_name: str, data: io.StringIO, primary_keys: List[str], import_mode: str):
 * put_row(self, table_name, row_data) - **\*DEPRECATED\*** Should use a SQL query instead.

## DoltCommitSummary
DoltCommitSummary is an object used to store metadata about a commit.

### Member Variables
 * hash - The commit hash
 * ts - The timestamp of the commit
 * author - The author of the commit

## DoltException
DoltException is the Exception the type of Exceptions raised when python's subprocess package executes a Dolt command
resulting in an error.

### Member Variables
 * exec_args - The arguments passed to python's subprocess.POpen in order to execute a dolt command.
 * stdout - The output stream of the subprocess.
 * stderr - The error stream of the subprocess.
 * exitcode - The exit code that the subprocess exited with.