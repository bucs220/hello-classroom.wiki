# Academic Honesty

## Bottom Line
None of git, Github or Gitlab have specific copy-prevention/anti-plagiarism code. If you want to try Github Classrooms as a way to prevent cheating, you'll probably be disappointed.

## What Github Classrooms Can Do

- Github Classroom has the ability for a professor or TA to set team size (where an individual assignment is a team of one). This is a decision made when creating a new assignment. When a group assignment is chosen, the "Maximum number of members in each team" field restricts the group size. The default is "as many as the students want".
- Github Classroom has the ability to restrict visibility of the repository created when a student accepts the assignment. This is controlled by the "Public" or "Private" radio buttons, which have explanatory text.
- Github Classroom allows you to restrict student admin permissions. Without this permission, they can't change visibility settings, ownership, or delete the repository ... all of which might be used to enable plagiarism. On the other hand, they will also be limited in what they can do with the repository after the class ends. For projects which might make good portfolio contents (like a capstone project), it might make sense to give the students ownership.

## What Github Classrooms Can't Do

- Nothing stops one student from giving the files to another student via thumb drive, etc. then having the second student do a `git-commit amend` to change
authorship of the repository history.
- Nothing in Github Classroom stops one student from changing permissions on a local filesystem and allowing another user to copy their working directory.
- Github Classroom doesn't perform any measurement of repository similarity. You will still need tools like [MOSS](http://theory.stanford.edu/~aiken/moss/).

Simply put, Git and Github only assure academic integrity to the same
extent as the file system the students are sharing (which is to say,
very thinly at best in our case). **To some degree, you and the TAs will
still have to police for integrity violations.**
