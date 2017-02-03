# lab feedback

based on e57d4ec

## Tests

- Tests for `Pet.compareTo()` (in Pet or its subclasses) should test multiple scenarios (rule of thumb: Test what should happen when things go right, what should happen when things go wrong (if possible) and what shouldn't happen ever -- in this case that means test for comparisons against the same object, lesser and greater objects, null, and a different but identical object. Also test pets with the same name but different type).
- `Pet.compareTo()` only needs to be tested at the level it is implemented, not in subclasses that inherit it with no changes (unless those subclasses change something else that will/might impact its behavior)
- `@Before` test setup methods should be used to set up things that are needed for many tests. [`PetTest.java`](https://github.com/Ryan-Gross1993/Polymorphism/blob/master/src/test/java/PetTest.java) currently only has one test, but it looks like the setup may have some content that belongs in that test. See what changes as you add more tests.
- Tests should match up with the classes they are testing. Don't create a separate class to test the `Comparable` behavior of `Pet.java` than the one that tests the rest of `Pet.java` -- this makes it confusing/difficult to find where the tests for a particular class are located.
- Repeated values in a single test method should be variables rather than repeated literals --if changing it one place requires changing it everywhere it will break if you miss one (see [this comment](https://github.com/Ryan-Gross1993/Polymorphism/commit/506d6b68dee2fa37092fd6b6388ca2a6ca1efbbd#diff-24d541fc1df8efdc76a0d4f38a4096d1) )

## Source



## Project

- [Remove .iml](http://stackoverflow.com/questions/30674208/why-iml-files-should-be-added-to-gitignore-what-should-be-placed-in-gitignore#30674242)
- Remove the file called [`src/main/.gitignore`](https://github.com/Ryan-Gross1993/Polymorphism/commit/fc895fd667e4bf9f59bea5da1ce703d6c30f997c) -- It's not doing anything and it's in the wrong place.