The real benefit of CLGen is the re-use of checklist items. Once you start adding checklists that refer to the same item, the generated code starts to build quickly.

The parking brake need to be checked before startup, but also after parking. We probably also want to check that the parking brake is off before landing. To do that, we need to add an off state:

<pre>
item("Parking Brake") {
    b = "controls/gear/brake-parking";
    state("ON", b > 0) b = 1;
    state("OFF", b == 0) b = 0;
    marker(0.0015, 0.6503, 1.7501, 2);
}
</pre>

Now we have both states defined, we can add more checklists that reference the parking brake:

<pre>
checklist("Startup") {
    check("Parking Brake", "ON");
}

checklist("Approach") {
    check("Parking Brake", "OFF");
}

checklist("Parking") {
    check("Parking Brake", "ON");
}
</pre>

When you generate the checklists, you'll see that more files are created:

<pre>
clgen wiki.clg
CLGen 1.1.1
/Users/richard/Desktop/Demo/startup.xml
/Users/richard/Desktop/Demo/approach.xml
/Users/richard/Desktop/Demo/parking.xml
/Users/richard/Desktop/Demo/checklists.xml
/Users/richard/Desktop/Demo/checklists.dot
/Users/richard/Desktop/Demo/checklists.pdf
Generation complete.
</pre>

Review the files and you'll see the parking brake definition is re-used for the on and off states, including the marker.

Looking at the number of lines of XML generated, we start to see the benefit of CLGen:

<pre>
wc -l *.xml
  25 approach.xml
   6 checklists.xml
  25 parking.xml
  25 startup.xml
  81 total
</pre>

So that's over 80 lines of XML generated from less than 20 lines of CLGen source. This ratio is typical of real checklists. You can expect to write about 20-25% of the lines of XML code that you would normally write, with clear benefits in terms of maintainability because item definitions are re-used.

Next: