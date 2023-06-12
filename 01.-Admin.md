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

# Expectations

We outline the following expectations for team collaboration:

1. Be kind. We are working together to improve this project, and leading with kindness will ensure that our collaboration occurs in a conducive environment.
2. Be respectful. This means that when you are merging code into main, you are respectful of the reviewer and collaborators. Detail what you are doing, how you are doing it, and convey that in a respectful tone.
3. Be communicative. Open-source development is challenging, in particular for complex environments such as ours. The more you communicate, the better will be your and your team's experience.
4. Be documentation-driven. A key pillar for sustainable and efficient development is proper documentatin. This means both commenting in-line for your code, but also creating business-level documentation to communicate to non-technical audiences.