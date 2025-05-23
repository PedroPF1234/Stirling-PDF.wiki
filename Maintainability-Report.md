# Introduction
As part of this project, our team contributed to the open-source project[ Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF), a locally hosted web-based PDF manipulation tool. Stirling-PDF enables users to perform various operations on PDF files, including splitting, merging, converting, reorganizing, adding images, rotating, compressing, and more.

The project is actively maintained and has extensive documentation, including a comprehensive[ Developer Guide](https://github.com/Stirling-Tools/Stirling-PDF/blob/main/DeveloperGuide.md) and[ Contribution Guidelines](https://github.com/Stirling-Tools/Stirling-PDF/blob/main/CONTRIBUTING.md), which makes it attractive and intuitive to new contributors. During our involvement, we analyzed the codebase, assigned and resolved issues, and interacted with the maintainers. These experiences allowed us to assess the project's maintainability.

In this report, we evaluated key maintainability metrics, such as source code quality, documentation, issue tracking, and community engagement. We decided to use a Likert scale (1 - Very Poor to 5 - Excellent). Each section provides a justification for the rating and possible improvements, reflecting our observations while contributing to Stirling-PDF.

# Source Code Quality
## Rating: 5 - Excellent
## Justification:
In general, the provided code was easy to read and interpret, seeming intuitive to refactor, change, or improve. It also follows an organized and fragmented structure, with components and functions that are used repeatedly only being written once and referenced as needed.

There were no particular challenges due to code quality, and we believe this eased our work when contributing to this project.

# Documentation
## Rating: 4 - Good
## Justification:
The project offers extensive documentation for developers and contains well-defined Contribution Guidelines, which can be found easily in the repository. We believe these two artifacts greatly help new contributors and offer a wide array of answers to questions that might appear during development.

However, the source code could benefit from some added comments in sections that are more complex, providing the developer with direct access to specific details of the project.

# Issue Tracker and Commit History
## Rating: 4 - Good
## Justification:
In general, commit messages followed the standard format and were detailed enough to understand the nature of the commit.
Issues were well categorized and had relevant labels attached to them. All three of the issues we helped resolve had detailed descriptions that clearly stated the problem to be solved or the feature to be implemented.

The issues were also correctly assigned and tracked by maintainers, allowing relevant individuals to see who was working on what and how their contributions were going.

We did notice a numerous amount of available Issue labels, which we imagine might be confusing for less-experienced contributors or developers who are new to Github.

# Community Support / Responsiveness
## Rating: 5 - Excellent
## Justification:
The community and maintainers of this project seem to be active most of the time, not providing frequent support or responses solely on weekends and holidays.

For all three of the issues, the maintainers provided frequent feedback on our contributions and were quick to answer our doubts, which, in turn, made it easier for us to finish our solutions to the issues.

As it is possible to verify on the repository, contributions are frequent and numerous, with several Pull Requests being approved and merged every day.

In general, this is a very active repository for both maintainers and contributors.

# Test Coverage and CI/CD
## Rating: 1 - Very Poor
## Justification:
The project has barely any tests, and the maintainers expect contributors to test their changes locally. Although we believe it makes sense for contributors to test their code, there is no assurance that newly developed code or features will not break previous implementations.

There are no automated or unit tests, which not only negatively impacts the previously mentioned topic, but also forces maintainers to test the contributor’s changes before approving a Pull Request. Although not critically, this does slow down the review process.

# Overall Maintainability Rating: **4 - Good**
This project has a detailed and well-organized structure, both in its source code as well as in its processes for contributions, which we believe made it easier for us to contribute.

The project’s documentation and frequent community support made it very intuitive and engaging to contribute to our issues. The well-structured source code also helped us to solve our issues faster and reduced confusion and doubts that could have appeared.

The only topics where we feel this project could improve are its testing and CI/CD Pipelines, which seemed too simple and generated further work for both maintainers and contributors.

To conclude, we believe that the Stirling-PDF project is a great open-source repository, with a great deal of tools and documentation for new contributors. It seems like an appropriate option for contributions to both junior and senior developers alike.