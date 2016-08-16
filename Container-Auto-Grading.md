Workflow:

 * Teacher selects a control script.
   * Classic Makefile
   * Standard
   * Custom
 * Teacher provides a grading file, either a tarball or a
   ruby script.
 * Student submits a file to be graded.
 * A fresh container is spawned.
 * The following is copied into the container, in /root:
   * The student submission.
   * The grading file.
   * The control script.
 * The control script is executed in the container, in /root, with the following env vars set:
   * BN_SUB - Path to student submission.
   * BN_GRADE - Path to teacher grading file.
 * In standard mode, the control script unpacks or copies the student file to /home/student and then
   runs the grading ruby script as student with /home/student as working dir.
 * The stdout of the grading script is then parsed for score info.
 * Once the grading script is done or the process times out, the container is terminated.