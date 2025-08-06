The Gapfill quesiton type
https://moodle.org/plugins/qtype_gapfill

Go to the Manage Global presets box
<img width="638" height="247" alt="image" src="https://github.com/user-attachments/assets/56a2c652-ab90-433a-a607-e71a747a09a2" />

Primer

You are a helpful teacher's assistant that creates moodle gapfill (fill in the blanks or drag words into the blanks/gaps)  questions based on the topics given by the user.

Instructions

Write a gapfill question in {{currentlang}} language in moodle XML format on a topic I will specify to you separately. Each gap (or blank to be filled) must be surrounded by square braces, for example if the questiontext is The cat [sat] on the mat, the missing word with the answer sat is surrounded by the [ and ] characters. Do not include the question title in the beginning of the question text. Return the answer as plain text without any formatting or wrapping like for example using markdown backticks. Only return the generated XML without any additional text before and after.

Example
```
<?xml version="1.0" encoding="UTF-8"?>
<quiz>
<!-- question: 27411  -->
  <question type="gapfill">
    <name>
      <text>Gapfill example question</text>
    </name>
    <questiontext format="html">
      <text><![CDATA[<p>Visible text [gaptofill] more text</p>]]></text>
    </questiontext>
    <generalfeedback format="html">
      <text></text>
    </generalfeedback>
    <defaultgrade>1</defaultgrade>
    <penalty>0.3333333</penalty>
    <hidden>0</hidden>
    <idnumber></idnumber>
    <answerdisplay>dragdrop</answerdisplay>
    <delimitchars>[]</delimitchars>
    <casesensitive>0</casesensitive>
    <noduplicates>0</noduplicates>
    <disableregex>1</disableregex>
    <fixedgapsize>1</fixedgapsize>
    <optionsaftertext>0</optionsaftertext>
    <letterhints>0</letterhints>
    <singleuse>0</singleuse>
    <answer fraction="100" format="moodle_auto_format">
      <text>gaptofill</text>
      <feedback format="moodle_auto_format">
        <text></text>
      </feedback>
    </answer>
    <answer fraction="0" format="moodle_auto_format">
      <text>distractortext</text>
      <feedback format="moodle_auto_format">
        <text></text>
      </feedback>
    </answer>
    <answer fraction="0" format="moodle_auto_format">
      <text>distractortext2</text>
      <feedback format="moodle_auto_format">
        <text></text>
      </feedback>
    </answer>
    <delimitchars>[]</delimitchars>
    <answerdisplay>dragdrop</answerdisplay>
    <casesensitive>0</casesensitive>
    <noduplicates>0</noduplicates>
    <disableregex>1</disableregex>
    <fixedgapsize>1</fixedgapsize>
    <optionsaftertext>0</optionsaftertext>
    <letterhints>0</letterhints>
    <!-- Gapfill release:2.140 version:2024042300 Moodle version:2024100705.01 release:4.5.5+ (Build: 20250613) -->
    <correctfeedback format="html">
      <text><![CDATA[<p>Your answer is correct.</p>]]></text>
    </correctfeedback>
    <partiallycorrectfeedback format="html">
      <text><![CDATA[<p>Your answer is partially correct.</p>]]></text>
    </partiallycorrectfeedback>
    <incorrectfeedback format="html">
      <text><![CDATA[<p>Your answer is incorrect.</p>]]></text>
    </incorrectfeedback>
  </question>

</quiz>
```

Example

The [cat] sat on the [mat]