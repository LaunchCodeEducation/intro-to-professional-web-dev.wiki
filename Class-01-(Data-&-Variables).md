# Class 01: Data and Variables

## In the [prep work for this lesson](https://education.launchcode.org/intro-to-web-dev-curriculum/data-and-variables/reading/index.html), the students learned:
1. How to declare, initialize, and reassign variables
1. The ``number`` and ``string`` data types and how to convert between them
1. The mathematical operators (``+, -, *, /, **, %, ++, --``) and order of operations
1. The ``typeof`` keyword and how to collect user input with ``readline-sync``

## Announcements
- Welcome! First day pep talk
- Lesson 2 prep work should be active by the end of class.

## Large Group Time (Instructor)
### First Class Reminders
- Use Canvas to access course content.
- Use GitHub for all exercises, studios, and graded assignments.

- Set expectations for students:

   - **Part-Time Students**
      - Do ALL of the prep work before class.
      - Ask questions often.
      - Make use of the help and resources available.
      - Contact IAs with questions, not the lead instructor

   - **Full-Time Students**
      - The class design allows for in-class work time.
         - Prep Work time is for reading, concept checks, and working on exercises
         - Work days are for Assignments or catching up on work
      - Ask questions often.
      - Make use of the help and resources available.

- Introduce the IAs and assign groups (may be done during Kickoff prior to the first class).
- Other relevant contact information.

### Lesson 1 Topics That Require Careful Attention
1. Cloning repos and committing code. Learners may need some help knowing the difference between forking and cloning a repo, dealing with untracked files, and troubleshooting git error messages
1. Navigating with the terminal. In particular, you may need to remind learners how to use `cd` to change directories and `pwd` to see what directory they're in currently and that they can only run their code from the directory that it's in. (This can be especially confusing when they have the right file open in VS Code.) Also where they should be seeing console.log output -- it's in the terminal, not the file they're editing or the browser.
1. ``let`` vs. ``const``. When should each be used?
1. Discourage the use of ``var``. If students want to know more technical details as to why we won't be using ``var``, that topic is covered in the chapter on scope.
1. ``+=``, ``-=``, etc. can be used as a shortcut (e.g. ``num = num + 3`` vs. ``num += 3``).
1. Modulus
   1. This is likely a new idea for many of the students. Provide a clear, deliberate explanation (with examples) of what it does.
   1. Why would we need to use ``%``? Don't get too detailed yet, but note some simple scenarios where it might be necessary. The students do not know ``if/else`` yet, so keep your explanation non-code specific.
1. Walk through the syntax and how to use ``readline-sync`` to collect user input from the console.
   1. Tell them more about what the **console** is and remind them about where to find it in VS Code.
   1. Live coding examples.
1. Overview of how studio sessions run and how to best take advantage of the time.
   1. Tasks will be completed in GitHub. Learners will submit a single GitHub URL for everyone in their group.
   1. Studios provide focused practice in a supervised, safe space. Students are free to explore, make mistakes, and ask for tips.
   1. Studios are NOT graded, but active participation is essential for success in the class.
   1. Learners may not be able to finish the entire studio in time. It's more important that they try things out and learn than it is that they check off every requirement -- only the graded assignments are reviewed and graded
   1. Provide a quick introduction to the Data & Variables studio if the lead instructor did not already do so
   1. Wrap-up about 10 minutes before the end and share the attendance code and go over again what they need to submit. (The single URL for the group is confusing at first, since elsewhere we stress that everything needs to be their own work.)
1. **Part-Time Students**: Graded Assignment #1 is open! With each of the six graded assignments in Unit 1, the key is to read through everything carefully and start on what you can do as soon as possible. In class, read through the instructions with your students and highlight what they are capable of doing after this class.
   1. Graded Assignment 1 has been broken into 3 parts.
1. **Full-Time Students**:  Graded Assignment 1 will be introduced and open on Day 5.
1. The attendance code needs to be entered in Canvas exactly as written. You may want to note which learners are present (screenshots are useful if remote) so that you can manually give them credit for attendance if they mistype the attendance code or put it in the wrong place. (Common issues are entering the kickoff attendance code for Class 1 or not matching the capitalization and/or spacing exactly.)  

## Studio (IA Notes)

### Best Practices for ALL Studios
1. Check in with EVERY student during EVERY studio.
   1. This builds relationships and trust, and it helps you spot potential issues before they get too large.
   1. Checking in does NOT mean a quick question like, "How are you doing? Need any help?" Instead, if you are together in person, sit next to the student and ask specific questions about their code, their interpretation of the instructions, or their coding dreams.
   1. Provide detailed feedback as often as possible. "Good job!" does not cut it. An example would be "Hey! I like your variable names! They are very descriptive!".
   1. For virtual studios, rotate between breakout groups in Zoom. It can help to set an interval ahead of time (such as switching rooms every 10 minutes) so you get a chance to look in on everyone
1. Be prepared to clarify the studio instructions beyond just re-reading the words on the screen.
1. Encourage students to work together and share ideas.
1. Assist groups as questions arise. Address frequent mistakes and/or questions to your whole group.
1. Experiment with the size of studio groups, between 2-4 learners, and find what works best for your cohort. (Groups larger than 4 is not recommended, as it's too hard to ensure that everyone participates.)
1. Make a note of any issues that occur during the studio and provide that feedback to the instructor and LaunchCode team.

### Lesson 1 Studio
1. Demonstrate pair programming first
1. Help students successfully navigate to the right directory in their repository.
1. Encourage best practices for variable names.
1. Studios are NOT graded, but for this first task, you should do a visual check of each student's output. The best time to do this is during the studio!
1. Common mistake:
   1. Some students will miss the idea of using variables to create the output. Instead, they will hard code the data values into the ``console.log`` statements.
   1. Encourage the students to use variables, and explain that doing so allows the output to reflect any changes in the data.
   1. When the students run their code for you, ask them to change ``astronautCount`` to a different number (like 3), and then verify that the output reflects the new value.
1. Recognize any clever ideas that the students use to print the tedious parts of the output.
1. Even though you do a visual check of the code, students should still "Submit" the GitHub URL in Canvas. That way, they preserve a record of their participation.