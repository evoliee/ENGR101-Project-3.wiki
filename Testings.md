# Core Code

<table>
  <tr>
    <th>Test Case</th>
    <th>Desired Outcome</th>
    <th>Actual Outcome</th>
  </tr>
  <tr>
    <td>Running program from default position (center of line)</td>
    <td>The robot reaches the finish line</td>
    <td>Test OK:  7th June
      <br>Test is ok, however  when the robot reaches the finish line it turns around going back along the course.</td>
  </tr>
  <tr>
    <td>Running program  with robot starting left of line</td>
    <td>The robot reaches the finish line</td>
    <td>Test OK: 7th June
    <br>The robot does a 360 spin before finding the line. 
    <br>Test is ok, however  when the robot reaches the finish line it turns around going back along the course.</td>
  </tr>
  <tr>
    <td>Running program  with robot starting right of line</td>
    <td>The robot reaches the finish line</td>
    <td>Test OK: 7th June
    <br>The robot does a 360 spin before finding the line. 
    <br>Test is ok, however  when the robot reaches the finish line it turns around going back along the course.</td>
  </tr>
</table>

The testing of the code went well. I ran the program several times on the core and each time the robot reached the finish flag. After each time when it reached the finish flag it turn around, but at least it reached the flag. I tried the same code on the completion, and each time when the robot got to the last left turn it has to take, it turns around. So there is still progress to be made from the core's code to the completion's code, but not a lot, just some few changes to let it work on the completion as well. 

# Completion Code
The testing of the completion code went well. I ran the program a lot of times and each time the robot reached the finish flag with no complications and without hitting any obstacles.

# Challenge Code

<table>
  <tr>
    <th>Test Case</th>
    <th>Desired Outcome</th>
    <th>Actual Outcome</th>
  </tr>
  <tr>
    <td>Running core/completion code on core map ("0" is entered)</td>
    <td>Core/completion code is run and the robot moves along the maze until it reaches the finish line</td>
    <td>Test OK: 17th June
      <br>The robot reaches the finish line and then turns around going nack along the course.</td>
  </tr>
  <tr>
    <td>Running core/completion code on completion map ("0" is entered)</td>
    <td>Core/completion code is run and the robot moves along the maze until it reaches the finish line</td>
    <td>Test OK: 17th June
    <br>The robot reaches the finish line and then turns around going nack along the course
    </td>
  </tr>
  <tr>
    <td>Running challenge code on challenge map ("1" is entered)</td>
    <td>Challenge code is run and the robot moves along the maze until it reaches the finish line</td>
    <td>Test OK: 17th June
    <br>The robot reaches the finish line. 
    </td>
  </tr>

  <tr>
    <td>Entering a number or character other than 1 or 0 when asked for which code to run</td>
    <td>An error is shown saying "invalid input"</td>
    <td>Test failed: 17th June
    <br>It runs the challenge code if  a number > 1 is entered, and it runs the competion code if an eroneous letter is entered.
    </td>
<td>Test OK: 17th June.</td>
<br> We changed the boolean x to a char so now it functions correctly.
  </tr>
</table>