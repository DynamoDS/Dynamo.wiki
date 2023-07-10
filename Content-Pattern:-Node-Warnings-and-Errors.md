Node warnings and errors alert the user to an issue with the graph. They notify the user of problems that interfere with normal graph operation by displaying an icon and expanded text bubble above the node. Node errors and warnings can vary in severity: Some graphs can run sufficiently with warnings, while others block expected results. In all cases, node errors and warnings are important tools to keep the user up to date on issues with their graph.

Follow these guidelines to ensure consistency and help save time when writing or updating node warning and error messages.

## Overview

Node warnings and errors appear above nodes, and users must hover over them to read the issue text. They are different from modal warnings and errors, which appear as separate dialogs and prevent the user from advancing until they've interacted with the dialog.

![example-warning](https://github.com/DynamoDS/Dynamo/assets/84459986/5b01b671-06d4-4349-8fac-a538b9c8de30)

Since node warnings and errors indicate a problem with a graph, expect the user encountering them to feel blocked and frustrated, especially if the issue is unfamiliar or unexpected. Messaging should strive to help explain and resolve the issue as quickly and efficiently as possible.

Language should be as clear and simple as possible. It should help minimize the need to leave Dynamo to ask for help from a colleague, forum member, or customer support. Be sure to explain:

- What happened to cause the warning or error
- How to get back on track
- How to avoid the situation that triggered the warning or error in the future

## Anatomy

A node error/warning message can include up to 4 distinct sections:

1. Warning/error title: Clearly state the warning. This should be an at-a-glance summary of the issue. Sentence case (capitalize only the first letter of the sentence and any proper nouns), 3-5 words, no end punctuation.
2. Briefly explain issue: Explain what most likely caused the message and what the implications are. Sentence case, 30 words max, normal sentence punctuation.
3. Help resolve issue: Provide advice on how to resolve the error or avoid it in the future. Sentence case, 35 words max, normal sentence punctuation.
4. Help link: Link to help documentation, if available. You can provide a more in-depth explanation, examples, and guidance in the expanded documentation. This should specifically be "Learn more" instead of any other variations.

![warning-content-pattern](https://github.com/DynamoDS/Dynamo/assets/84459986/1e37636c-db13-46bc-97e2-b9a2334b710b)


## Guidelines

| Do's      | Don'ts |
| ----------- | ----------- |
| Word choice   |
| Use descriptive, clear, and concise language. As much as possible, imagine you are explaining the issue to a non-technical friend. <ul><li>Example: Empty value received</li><li>Example: Unable to create PolyCurve.</li></ul>      | Don’t use jargon or highly advanced technical terms. More technical explanations can be provided in the expanded help.<ul><li>Example: Dereferencing a non-pointer</li><li>Example: PolyCurve.ByPoints operation failed.</li></ul>       |
| References to node names and input types   |
| Minimize use of node names in running text when possible. When including node names and full input types improves clarity, use formatting to improve readability and reduce visual clutter. <ul><li>Example: The node received an input type it cannot use. <br><br>Input expected: Autodesk.DesignScript.Geometry.Curve<br>Input received: Function</li></ul>   | Avoid using node names and full input types in running text. It reduces scannability and can be confusing to read. <ul><li>Example: Surface.ByPatch expects argument type(s)(Autodesk.DesignScript.Geometry.Curve), but was called with (Function).</li></ul>        |
| Tone   |
| Messaging should seek to calmly help the user solve the issue. Be succinct to help the user proceed. <ul><li>Example: Save your work and reload the graph.</li></ul>       | Don't deviate from a professional tone or be needlessly verbose. <ul><li>Example: Giving the Dynamo VM a new lease of life can potentially make it feel happier and behave better.</li></ul>      |
| Focus on explaining and resolving the issue, not identifying who's at fault.<ul><li>Example: Make sure the upstream nodes have non-empty values.</li><li>Example: To create a PolyCurve, provide a non-empty list.</li></ul>      | Don't blame the user. Don't say "sorry."  <ul><li>Example: You didn't provide an input.</li><li>Example: Sorry, but we can't make a PolyCurve from an empty list.</li></ul>      |
| Punctuation   |
| To reinforce a calm, helpful tone, use periods at the end of sentences, or question marks for questions. <ul><li>Example: Unable to loft.</li></ul>      | Never "yell" at the user by using exclamation points. <ul><li>Example: Unable to loft!</li></ul>      |