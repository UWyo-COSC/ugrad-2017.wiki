## Update: After Undergraduate Committee Meeting on Oct 11th

This document was discussed at the Undergraduate Committee Meeting on Oct 11th, and we discussed some important reservations:

* 1010-2030 may not be enough programming to move on to upper division work.
* 2030 may get overloaded if it has to do both "data structures" and "object-oriented programming", so if 1010 becomes structured programming, that may seriously hurt 2030.
* 1010 should really cover some problem solving skills.

To address this, we are considering a revised framework that has these ideas:

1. Course A adopts the CS1 course from Harvey-Mudd.  The advantage here is that the HMC CS1 course covers OOP. Granted, it’s in a later chapter, but it does cover it in connection with game programming, and it covers classes, instances, object identity, state, behavior, subclassing, and overloading. Note that the Harvey-Mudd course is really a CS1 course, not a CS0 course. Moreover, its audience is Harvey-Mudd students, which means engineers and scientists. So adopting this course means that we are saying "no" to the idea of having a computational thinking intro course. In particular, this course would be accessible to STEM students from many different backgrounds, but would probably not be suitable for non-STEM students.
2. Course B is a CS2 course that we can teach in Python. The reason to stick to Python is to avoid overloading Course B with having to do both data structures and Java/OOP.  I would look at a candidate textbook like 

	* "Data Structures and Algorithms in Python” by Goodrich, Tamassia, and Goldwasser
	* “Data Structures and Algorithms with Python” by Lee and Hubbard

3. Course C is an introduction to programming with real memory, so it would be similar to our current 1030, but it would really focus on preparing students for dealing with pointers, and maybe a little bit of the memory hierarchy. I’m torn on whether this should be its own course, fully merge with 2150, or some new envisioning that splits the “system programming” track between Course C and a new version of 2150.
4. Maybe we can offer a 2-hour, purely lab-based course called “Java Programming”?  Its only purpose would be to give students credit for learning Java mostly on their own in preparation for the Mobile App courses, or just to get a job. I think the only other upper-division course that uses Java is my own database course, but I could easily switch that to Python (even if it means I have to use Django for the webapp project.) There could be others, like “C# Programming”, “R Programming”, “Swift Programming”, and so on. I imagine that these would be entirely project based, only labs, no lectures, and taught by grad students.

Note: The rest of this page is unchanged from the meeting, so it archives the original framework.

## Executive Summary

* 1010 is a basic introduction to programming course, either with a CS0 or CS1 background. Possible Python, Snap!, JavaScript, or some other language that is very nice to beginners.
* 2030 is an introduction to OO programming and data structures. It fits nicely in a CS2 context.  Prerequisites: 1010 or equivalent.
* 1030 is an introduction to high-level systems programming. So this is similar to our 1030 course, but with a focus on memory management. Prerequisites: 1010 or equivalent.

2030 becomes the main prerequisite course to advanced computing, and 3020 loses its special gatekeeper status. We have a "theory track" for majors, consisting of 2300, 3020, 4200. The upper division system courses (OS, networks, Linux programming) have prerequisites of both 1030 and 2030.

## The Challenge

The 1010-1030-2030 sequence is our "learn-how-to-program" sequence, and it's of supreme importance for our majors and those of other disciplines. However, we have some issues with it:

* Some feel that students can get through 1010-1030-2030 without learning *enough* programming. For example, Lars (new to the department, so to some extent unbiased)recently opined that students in 3020 did not feel comfortable with pointers or references.
* Some worry that requiring this sequence results in 12 credit hours of learning how to program, which is excessive for students interested in a minor or one of the new certificates. If you also thrown in 3020 into the mix, that's *sixteen* hours (make that *nineteen* if you take into account the 2300 prerequisite for 3020). That explains to some degree why it's impractical for students who chose to major in lesser disciplines to minor or do a certificate with computer science. It's also a serious roadblock for students who may otherwise transfer into computer science.

## Guiding Principles

Here are some guiding principles for the sequence (for our majors):

1. Students should learn the basics of imperative programming (variables, basic control flow (sequence, selection, iteration), functions)
2. Students should learn basic data types (numbers, strings, arrays, booleans, enumerations, records)
3. Students should learn OO concepts (state, behavior, identity, methods, classes, instances, interfaces, inheritance, encapsulation, modeling)
4. Students should learn advanced control flow (e.g., exceptions, inversion of control)
5. Students should be exposed to some framework (e.g., Java SE API, C++ STL) so they can learn others later (e.g., Android Toolkit, ARKit, or OpenCV)
6. Students should learn basic data structures (lists, trees, hash tables; maybe circular lists, graphs)
7. Students should learn about basic I/O (e.g., reading/writing a csv file)
8. Students should learn about memory (pointers, malloc/free, garbage pointers, memory leaks, reference counting, row-major vs. column-major)

## Stakeholders

We have 12 hours of basic programming. What would be nice is to find a way to break these 12 hours so that we can address the needs of different stakeholder constituencies:

* **Our majors:** They need to know everything in that list, period
* **Application Programmers:** These are students who want to *use* computer science in their disciplines, but without any deep interest in computing per se. Think of social studies majors who use statistics every day, for example, but have absolutely no desire for becoming statisticians or data scientists. These guys are probably not going to write code in C and C++, but may want to learn how to write their own simulations or machine learning tasks using Java or Python. They may even want to write an Android app.
* **Systems Programmers:** These folks are interested in programming their Arduinos, Berries, or micro controllers, etc. They need to get close to the hardware, so they probably have to be comfortable with C or C++ (if not assembly).

## Framework

* **1010:** This becomes a basic CS1 course, maybe with a Computational Thinking flavor, to appeal broadly to non-majors. It would have a significant programming component (Principles 1 and 2). It may also have another dimension, like "broad overview of computer science" or "applications of computer science" or "social implications of computer science". This feels like a CS0 or CS1 course to me, depending on what we want to do.
* **1030:** This would remain close to the current 1030 course. It would be an "introduction to systems programming" course to students who already know how to program.  Primarily, it should focus on Principles 3, 5, 7, and especially 8. This is mostly a CS1 course, but with C++ instead of a friendlier-to-beginners language.
* **2030:** This becomes a data structures class for students who already know how to program. It would work on Principles 3, 4, 5, 6, and 7 (with a heavy emphasis on 3 and 6). This is definitely a CS2 course.

The requirements would be

* Application programmers need to take 1010 and 2030.
* System programmers need to take 1010, 1030, and most likely 2030.

For our majors, this new sequence allows more flexibility:

* Take 1010 in one semester, then 1030 and 2030 **concurrently**, then on to the advanced coursework.

This new sequence is especially nice for people who want to minor in COSC or take one of the new certificates. E.g., here is a possible ML certificate:

* 1010 (4)
* 2030 (4)
* 4550 (3)
* 4555 (3)
* 4570 (3) ?

That's either 14 or 17 hours, and could be taken in as few as 4 semesters. Currently, the minimum (i.e., waiving 1010) sequence would require 1030, 2030, 2300, 3020 before any AI courses.  That's 15 hours and 3 semesters before getting to the fun stuff.

## Caveat

I'm super-sensitive to the idea that students can get through 1010-1030-2030 without learning *enough* programming. That worries me especially when we're talking about reducing the number of required courses in the sequence, and it worries me even more when I consider my own anecdotal observation that many students don't feel comfortable with programming until after 1010-1030-2030 **and** 3020. (For those keeping score, that's 19 hours of computer science coursework into the program!)

I don't have an answer for this, but I would have to say that we need to anticipate and **expect** a high failure rate.  E.g., I don't know what our failure rate for the current 1010/1030 is, but the worldwide standard is 1/3 failure rate for a CS1 course. I have not found similar data for CS2 courses, so I don't know the national average.

But what I do believe is that it will be nearly impossible to ensure that students who take the abridged, non-systems, 1010-2030 sequence will be capable programmers, unless we set high expectations for students in these courses and have the courage to fail the students who do not meet these expectations. Unless we coalesce around this, I think we should leave the sequence as is, so that all students see basic programming principles enough times in order for it to click, e.g., to feel comfortable with pointers, as Lars observes.