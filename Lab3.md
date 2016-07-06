<h1>Lab 3</h1>

Write a concurrent C program that simulates a university secretariat and a set of k students requiring
service. The parameter k is given as an argument in the command line. Implement each student as a
thread.<br><br>

The secretariat has NUM_OFFICES "normal" offices to process the student files, and a "special"
office in which a student goes if her/his file requires additional processing. Each office is a thread.
All threads are created by the main thread, which then terminates.
A student enter the secretariat queue after sleeping a random time (between 1 and 10 seconds).
The student thread waits in a common queue, and is served by an available "normal" office.
The office threads take their next student from the shared “normal” queue.
The student thread prints its identifier (a number from 0 to k-1) and the available office number
(a number from 0 to NUM_OFFICES-1).<br><br>

Ex.: student 0 received answer from office 1<br><br>

The service lasts a random number of seconds (between 3 and 6).<br>
When served by the office, the student prints its identifier and the number of the serving office.<br><br>

Ex.: student 0 terminated after service at office 1<br><br>

The office clerk may decide (randomly, but 40% of the times) that the student file needs additional
information. It informs the student, that has to go to the “special” office, and to come back to the
same office for further service. In this case, the student thread prints a string such as:
”student 4 going from normal office to the special office\”.<br><br>

When served by the special office the student prints a string such as:<br><br>

”student 4 served by the special office”<br><br>

The office for special cases serves one student at a time in a random number of seconds (between 3
and 6). After this service, the student comes back to the previous “normal” office, but has
precedence with respect to the students waiting in the “normal” queue.<br>

In this case, the thread prints a string such as: ”student 2 going back to office 1”.<br><br>

The office service after special processing is faster: it lasts only 1 second.<br><br>

When served again by the previous office, the student prints a string such as:<br><br>
”student 2 completed at office 1”<br><br>

In any case, a student thread finally prints a string such as:<br><br>

”student 3 terminated after service at office 0”, then it exits.<br><br>

When the last student has been served, all threads must terminate.<br><br>
Hints:
- Use send and receive for inter-thread communication on shared buffers
- Use a condition to check if messages are present in the shared normal queue, or in the urgent
queue of each office.
- The typedefs and global variables are given in office.h
- Use pthread_cond_broadcast rather than pthread_cond_signal
to awake all offices waiting on the condition.
