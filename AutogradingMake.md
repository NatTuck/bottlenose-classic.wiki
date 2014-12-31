# Bottlenose: Auto-grading with a Makefile

This is the original method for building auto-grading scripts with Bottlenose. It'll be deprecated at some point, but it's what's worth documenting right now.

Each assignment allows three files to be uploaded:

 * The assignment file - students are expected to download and work from this.
 * The solution file - for your reference.
 * The grading file - a .tar.gz archive containing grading scripts.

The grading file should contain a Makefile with at least two rules:

 * "make" should build a correct assignment.
 * "make test" should run a test script.

The test script also goes in the grading file, and should run tests on the submitted assignment. It should provide output in [TAP](http://testanything.org/) format.

Check out these files in the Bottlenose source as examples:
 * test/fixtures/files/HelloWorld-grading.tar.gz - A grading file.
 * test/fixtures/files/HelloWorld.tar.gz - A valid solution.

The grading process:
 * The grading tarball is unpacked into a temporary directory.
 * The student submission is copied into that directory, over the grading tarball.
 * The student submission is unpacked if it's a tar.gz archive.
 * "make" is run in a sandbox to build the submission.
  * If the student included a Makefile, this is *their* Makefile.
 * The grading tarball is unpacked again to guarantee that the Makefile, test script, and any additional test data are from the instructor.
 * "make test" is run in a second sandbox to test the submission.