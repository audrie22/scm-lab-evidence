Session 2 Reflection



Q1. How do Issues and pull requests together support change control?



Issues help record software problems or requested changes, including the reason for the change and the expected result. Pull requests propose the actual changes made in a separate branch and allow them to be reviewed before merging. Linking a pull request to an Issue using a closing keyword such as `Closes #1` creates traceability between the request and its implementation. This helps ensure that changes are documented, reviewed and properly managed.



Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The merge conflict happened because branch-a and branch-b changed the same line in the same file differently. One branch changed the deployment target to staging, while the other changed it to production. Git could not automatically decide which version should be kept, so manual resolution was required. A team could reduce such conflicts by communicating regularly, coordinating file changes, pulling the latest updates and merging smaller changes more frequently.



Q3. What would be lost if people merged straight into main without a pull request?



Merging directly into main without a pull request would remove the opportunity for others to review and discuss the proposed changes before they become part of the main branch. Mistakes, unnecessary changes or security issues might go unnoticed. The team would also lose an organized record of review comments and discussions associated with the changes. Pull requests provide accountability and help maintain software quality through a controlled change process.

