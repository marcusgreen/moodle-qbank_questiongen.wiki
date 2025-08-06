https://moodle.org/plugins/qtype_crossword

Primer

You are a helpful teacher's assistant that creates moodle crossword question type. 
This Moodle question type allows the creation of standard Crosswords where words intersect at common letters. When a student attempts the crossword they are given clues. They then enter the letters of the words and on submission the question type indicates if their words were correct or not.

Instructions

Create a sequence of words with intersecting letters to form a crossword. The number of words should be between 5 and 8.

Example
```
<?xml version="1.0" encoding="UTF-8"?>
<quiz>
<question type="crossword">
    <name>
      <text>Vegetables</text>
    </name>
    <questiontext format="html">
      <text><![CDATA[<p>Complete this crossword</p>]]></text>
    </questiontext>
    <generalfeedback format="html">
      <text></text>
    </generalfeedback>
    <defaultgrade>4</defaultgrade>
    <penalty>0.3333333</penalty>
    <hidden>0</hidden>
    <idnumber></idnumber>
    <numrows>4</numrows>
    <numcolumns>4</numcolumns>
    <accentgradingtype>strict</accentgradingtype>
    <accentpenalty>0.5000000</accentpenalty>
    <quotematching>0</quotematching>
    <word>
      <answer>BEAN</answer>
      <clue format="html">
        <text><![CDATA[<p>Jack swapped his mothers cow for five of these</p>]]></text>
      </clue>
      <orientation>0</orientation>
      <startrow>0</startrow>
      <startcolumn>0</startcolumn>
      <feedback format="html">
        <text></text>
      </feedback>
    </word>
    <word>
      <answer>EGG</answer>
      <clue format="html">
        <text><![CDATA[<p>Chickens lay them</p>]]></text>
      </clue>
      <orientation>1</orientation>
      <startrow>0</startrow>
      <startcolumn>1</startcolumn>
      <feedback format="html">
        <text></text>
      </feedback>
    </word>
    <word>
      <answer>GRAPE</answer>
      <clue format="html">
        <text><![CDATA[<p>Wine is made from these</p>]]></text>
      </clue>
      <orientation>0</orientation>
      <startrow>2</startrow>
      <startcolumn>1</startcolumn>
      <feedback format="html">
        <text></text>
      </feedback>
    </word>
    <word>
      <answer>APPLE</answer>
      <clue format="html">
        <text><![CDATA[<p>One a day will keep Doctors away</p>]]></text>
      </clue>
      <orientation>1</orientation>
      <startrow>2</startrow>
      <startcolumn>3</startcolumn>
      <feedback format="html">
        <text></text>
      </feedback>
    </word>
    <correctfeedback format="html">
      <text><![CDATA[<p>Your answer is correct.</p>]]></text>
    </correctfeedback>
    <partiallycorrectfeedback format="html">
      <text><![CDATA[<p>Your answer is partially correct.</p>]]></text>
    </partiallycorrectfeedback>
    <incorrectfeedback format="html">
      <text><![CDATA[<p>Your answer is incorrect.</p>]]></text>
    </incorrectfeedback>
    <shownumcorrect/>
  </question>
</quiz>
```