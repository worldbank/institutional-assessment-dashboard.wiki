# Software Requirements

Ideally, this section should be populated with the following requirements:

1. Programming language: R, Python or both.
2. Package requirements: exhaustive list of all libraries used in our workflow, including their version.
3. Credentials: are there any environmental variables we need, to ensure confidentiality before public release? How can a member of the team access PositConnect?
4. Data access: in the current version of CLIAR, parts of the data are made available in the repository, and part of it is confidential within the WBG OneDrive. Ideally, all of the data should be removed from the repo, until it is vetted by the MicroData Library.

# Workflow

To start developing CLIAR dashboard, please follow the following steps:

1. Clone the repository to your local computer.
2. Install required packages, using the `renv` package and following [these instructions](https://rstudio.github.io/renv/articles/renv.html).
3. Request access to data from project administrators.
4. Create a separate branch to develop your code base.
5. Once the functionalities are mature and operational, issue a pull request to merge into main.