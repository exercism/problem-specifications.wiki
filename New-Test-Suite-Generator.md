## Writing a New Test Suite Generator

We will be looking at the Hamming exercise and will hopefully show how
this was put together.

The files that support a Test Suite Generator:

* hamming.json

The files that 'generate' part of the the Test Suite Generator (example
track - Ruby):

* xruby/bin/generate-hamming
* xruby/lib/hamming_cases.rb
* xruby/exercises/hamming/example.tt 

The `hamming.json` file holds the metadata for the tests for each track.
These tests tend to be very basic, an assertion of true or false or a
match to a string and this information is stored in the form of JSon.

The `*_cases.rb` file holds the helper methods for creating the actual
tests.

The `example.tt` file in the exercise folder is what is used to populate
the actual `hamming_test.rb` file.

The `bin/generate-hamming` file is the generate executable, that uses
the `lib/gemeator.rb` file as the control, and puts everything together.

When you create the `lib/*_cases.rb` file for your new exercise, you
will notice that the methods match up with what is in the `.json` file,
and you can create helpers as you need them to put those things
together.

It may be easier to see a more complex test generator suite to notice
this.  A good example may be the `clock` exercise that has more than one
level of cases.
