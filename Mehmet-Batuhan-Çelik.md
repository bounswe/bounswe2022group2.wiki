
<img align="left" src="https://avatars.githubusercontent.com/u/63948452?v=4" width="125" height="125">
Hello! I am Batuhan Çelik, a computer engineering junior at Boğaziçi University. Welcome to my personal page for CMPE 352! Besides the curriculum I worked at Nokia as a TCP/IP automation intern, worked as a telecommunication engineer for 3 weeks, and learned full stack development and networking. In addition to that I have experience working on DNNs, especially CNNs. In overall, I am interested in theoretical side of CS. 

<br />
<br />

## Skills and Interests

<details open>
<summary>Skills</summary>

<!---Note the **double enter** or else Markdown won't work--->
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=java&logoColor=white)

![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)

![LaTeX](https://img.shields.io/badge/latex-%23008080.svg?style=for-the-badge&logo=latex&logoColor=white)

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)


</details>

<details><summary>Interests</summary>

<!---Note the **double enter** or else Markdown won't work--->
* State of art technologies
* Literature
* Japanese culture, and society
* Music(Guitarist)
* Roman history

</details>

***
## Contact Information
* <a href="https://github.com/mbatuhancelik" target="_blank" rel="nofollow"><img alt="GitHub" src="https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" /></a>
* <a href="https://www.linkedin.com/in/mehmet-batuhan-%C3%A7elik-9a8795172" target="_blank" rel="nofollow"><img alt="Bahrican's Linkedin" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
* <a href="mailto:batuhancelik.boun@gmail.com" target="_blank" rel="nofollow"><img alt="Mail Address" src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>


## CMPE 352 Weekly Work
<details open><summary>Week 1</summary>

<!---Note the **double enter** or else Markdown won't work--->
|Task|Duration|Type|Link (optional)|
|-----|:--------:|:------:|:--------:|
|Attended to the first meeting with the team|1h 15m|Meeting|[Corresponding Issue](https://github.com/bounswe/bounswe2022group2/issues/2#issue-1160034106)|
|Created the personal wiki page|30 minutes|Documentation|[Personal Wiki Page](https://github.com/bounswe/bounswe2022group2/wiki/Mehmet-Batuhan-Çelik)|
|Created the template for personal wiki pages| 45 minutes|Documentation|[Personal Information Template](https://github.com/bounswe/bounswe2022group2/wiki/Personal-Information-Page-Template)|
|Researched about how to use git and how git works internally|4 hours|Research|[Git Research Wiki Page](https://github.com/bounswe/bounswe2022group2/wiki/Git-Summary)|
|Researched some GitHub repos|1.5 hour|Research|[Git Repos Wiki Page](https://github.com/bounswe/bounswe2022group2/wiki/Repos-We-Liked)|

You can find a summary of what I presented to my group last week.

<details><summary><h2>Report About Git Research</h2></summary>

# Report:

Git is developed by a kernel developer in 3 weeks ⇒ ITS COMPLICATED

### How does git work:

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

### Why git is so efficient

Since all comparable commit data is hashed in a single hash to generate a commit ID, comparing commits is an extremely fast operation.

It uses an simple and intrinsic database management system to store and access the commits.

It only stores minimal changes in files, not the whole files

Comparing remote commits to local commits are done by only sending the commit ID’s over the network

Sources:

Git for ages 4 and up: [https://www.youtube.com/watch?v=1ffBJ4sVUb4](https://www.youtube.com/watch?v=1ffBJ4sVUb4)

Advanced Git : [www.raywenderlich.com/books/advanced-git/](http://www.raywenderlich.com/books/advanced-git/)

</details>

<details><summary><h2>Git repos I liked</h2></summary>

### [Pytorch](https://github.com/pytorch/pytorch)

Pytorch is a powerful open-source deep learning library for python based on torch used in research, industry, and teaching.

In their repository, hey they have a very detailed readme including a detailed introduction, installation guide, and build status. Even though its quite long, its well organized and accessing the content is easy with the readme. Moreover, there is a even more detailed wiki. Wiki begins with an “best practices” page for wiki entries to standardize the wiki pages and it includes an “how to contribute” guidebook to facilitate the open source contribution. In addition, they stated linting rules to standardize the source code in the wiki too. Besides these, the wiki explains design plan and library usage in a well structured manner. Even tough they use github issues for issue management, labels are not well maintained, yet they address the issue and fixing efforts in the wiki.

### [Parse Server](https://github.com/parse-community/parse-server)

Parse server is an backend package runnable on Node.js enabled environments based on express.js

They have wonderful issue management with well documented issues and sufficient but not many labels with an intuitive color code. Their detailed readme contains all the required information  to getting started like build status, compatible technologies, and possible use cases complemented by external links. In addition, implementation details and contribution guide is well documented in the wiki.

</details>