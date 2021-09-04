**Introduction:** <br/>
A unit can be almost anything you want it to be -- a line of code, a method, or a class. Generally though, smaller is better. Smaller tests give you a much more granular view of how your code is performing. There is also the practical aspect that when you test very small units, your tests can be run fast; like a thousand tests in a second fast.< br/>

Consider this sample code:<br/>

def divider (a, b)<br/>
  return a/b<br/>
end<br/>
Using Ruby, those small tests might look something like this:<br/>

class smallTest < MiniTest::Unit::testCase<br/>
  def tiny_test<br/>
    @a=9<br/>
    @b=3<br/>
    assert_equal(3, divider(a, b))<br/>
  end<br/>
end<br/>
This example is overly simple, but it gives you an idea of what I mean by small. Small tests also have the benefit of making it harder to cross systems -- from code into a database, or 3rd party system. Strictly speaking, there isn't anything wrong with crossing systems, but there are consequences like gradually slowing your tests. A few years ago I worked for a company where this crept into the test set, eventually we had thousands of tests, set up and tear down scrips for the database, and also a test suite that took hours to run.<br/>

**Test Driven Development:** <br/>

Test Driven Development, or TDD, is a code design technique where the programmer writes a test before any production code, and then writes the code that will make that test pass. The idea is that with a tiny bit of assurance from that initial test, the programmer can feel free to refactor and refactor some more to get the cleanest code they know how to write. The idea is simple, but like most simple things, the execution is hard. TDD requires a completely different mind set from what most people are used to and the tenacity to deal with a learning curve that may slow one down at first. <br/>

**Few Of Our Unit Test Results:** <br/>

![](https://github.com/nafisharadishmam/A-unique-system-to-keep-track-of-movies-which-one-watched-in-a-rating-based-system-with-description/blob/Ishmam's-part-of-codes/Unit%20test1f.png) <br/>

![](https://github.com/nafisharadishmam/A-unique-system-to-keep-track-of-movies-which-one-watched-in-a-rating-based-system-with-description/blob/Suchana's-Part-of-codes/Unit%20test%20suchana%201.png)

![](https://github.com/nafisharadishmam/A-unique-system-to-keep-track-of-movies-which-one-watched-in-a-rating-based-system-with-description/blob/main/nahid.PNG)

![](https://github.com/nafisharadishmam/A-unique-system-to-keep-track-of-movies-which-one-watched-in-a-rating-based-system-with-description/blob/main/Nishat.PNG)