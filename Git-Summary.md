# Git Summary
Git is an open-source version control system (VCS). VCS is a useful tool for collaborating with software engineers and storing the history of their work.
VCS can have two different approach, VCS that has been de-entrilized (DVCS) and that has been centralized (CVCS)
Git is simple to understand and use, with a small footprint and lightning-quick performance. With capabilities like cheap local branching, convenient staging areas, and numerous workflows, it outperforms SCM solutions like Subversion, CVS, Perforce, and ClearCase.

Git is a distributed version control system (DVCS), which is advantageous in the event of server failure. Because CVCS is reliant on a central server, there is a risk of losing all work and data. Clients in DVCS fully mirror the whole repository, which means that if the server fails, any client can restore the repository. Clients can also access the repository in DCVS while they are not connected to the internet.

## How does Git work?
When you initiate a repo and add a file to git, git starts to watch secondary memory write operations regarding that file. Git stores all operations line by line for each file in a binary object. When changes are committed a commit object is created using this binary object. Each commit object points to a (in terms of merge commits two) previous commits, constructing a acyclic directed graph. In addition to previous links, each commit object has an unique ID that is summation of content, author, date, log, previous commit encrypted in SHA-1. Thus, comparing two  commit objects is O(1) operation.

Using these 3 design choices, one can construct the all files watched by git using commit objects. To do so:

⇒ Navigate to the designed commit object, since all commit objects are stored in secondary storage with an unique ID, as long as ID is known, this is just a lookup

⇒ Go to previous commit, and continue going to parents until you find the first commit, or the current commit object.

⇒ Gather file change data stored in the commit objects

⇒ Execute the file changes again

Thus, any stage with known commit id can be reconstructed in a fast manner. By doing so git can store changes changes made in parallel and reconstruct files at any commited point of time. By doing so it can provide version control system service.

### Branches:

Each git repo has a main thread of commit objects named ‘master’ or ‘main’. When programmers want to develop several features in parallel, for the sake of abstraction, dividing threads is beneficial. Instead of creating new repos, git introduces branching operation which creates a new thread of commit objects that diverges from master thread to be merged later. Each of these 2 threats store a stage of source code that are different but comes from a common ancestor. Programmers can jump between branches to develop different features, at each jump git will reconstruct watched files to restore branches state. When features are done, branches can be merged together to produce the final source code.

### Merging:

When development of different branches end, they need to be combined to finalize the source code, aka merged. Lets assume we want to merge commits A and B. Since git stores commit objects in an acyclic graph that originates from a single point, A and B commit objects must have a common ancestor which can be found by shortest path algorithms or a simple BFS. By tracing from A to common ancestor and collecting all the changes made during development of A branch can be collected. By applying these changes to B, A and B is merged. Notice that Git stores changes line by line. If the same line is changed during development of both A and B, a merge conflict occurs. To resolve this a programmer should check the both lines from A and B and decide on one of them or write a new line to replace the both.

### Tags:

You can add tags to branches to indicate their properties. Tags differ from branches by being static while branches point to their last commit objects.

### Working Together

By sharing commit object graphs, one can ensure that every one using that graph has the same source code. Today, by synchronizing our graph to a server we can work with thousands of other developers! To do so git stores remote partners with different tags most common being the origin. When the origin commit graph and our commit graph is synchronized, both partners store a tag for others last commit. Once the next synchronization begins, the receiving side checks if its in the last synchronization point. If it is, sending side’s commit objects are accepted. If it is not, receiver asks sender to merge the changes made in receiver to push their changes.

### Why Git is so efficient?

Since all comparable commit data is hashed in a single hash to generate a commit ID, comparing commits is an extremely fast operation.

It uses an simple and intrinsic database management system to store and access the commits.

It only stores minimal changes in files, not the whole files

Comparing remote commits to local commits are done by only sending the commit ID’s over the network

## Most-common Git Commands
Git commands are a distributed version control system for tracking changes in any set of files. They were originally designed for coordinating work among programmers who were operating source codes during software development. Here are 10 Git commands which are used most-frequently:

* Git clone 
* Git branch 
* Git checkout
* Git status
* Git add
* Git commit
* Git push
* Git pull
* Git revert
* Git merge

For more detailed information, you can visit [here](https://www.freecodecamp.org/news/10-important-git-commands-that-every-developer-should-know/).
Also, check out our [Git commands page](https://github.com/bounswe/bounswe2022group2/wiki/Git-Commands).

## Fun Fact: Creator of Git is Linus Torvalds, who is also the creator of the Linux kernel. For more detail, visit [here](https://www.linuxfoundation.org/blog/10-years-of-git-an-interview-with-git-creator-linus-torvalds/#:~:text=Linus%20Torvalds%2C%20the%20creator%20of%20Linux%2C%20took%20the%20challenge%20into%20his%20own%20hands%20and%20disappeared%20over%20the%20weekend%20to%20emerge%20the%20following%20week%20with%20Git.).


## References

* https://www.freecodecamp.org/news/10-important-git-commands-that-every-developer-should-know/
* https://git-scm.com/
* Git for ages 4 and up: [https://www.youtube.com/watch?v=1ffBJ4sVUb4](https://www.youtube.com/watch?v=1ffBJ4sVUb4)
* Advanced Git : [www.raywenderlich.com/books/advanced-git/](http://www.raywenderlich.com/books/advanced-git/)
* Git Cheatsheet: https://education.github.com/git-cheat-sheet-education.pdf
* Also visit [our command table](https://github.com/bounswe/bounswe2022group2/wiki/Git-Commands).