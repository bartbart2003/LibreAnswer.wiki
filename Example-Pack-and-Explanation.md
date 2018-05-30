# Example Pack + Explanation
## Example pack
`"geography","Geography","fa","globe","standard","bartbart2003","Question pack with questions about geography.","English","MIT License","fh","4"`  
`# Hope you enjoy this pack! :-)`  
`"What is the capital of Belgium?","","","Population: about 177 thousands","Brussels","Seoul","Tokyo","Paris","1","abcd",""`  
`"Which cities are in France?","","","2 of the answers are correct","Paris","London","Warsaw","Nantes","tfft","tf",""`  
## Explanation
The first line contains information about the question pack:
- packname: "geography"
- display name: "Geography"
- icon: "globe" from FontAwesome
- pack type: "standard"
- pack author: "bartbart2003"
- description: "Question pack with questions about geography."
- language: "English"
- license:: "MIT License"
- attributes: "fh"
- difficulty: 4 (4/5)

The second line is a **comment**. Comments start with # and they are ignored while importing. You can write anything you want there, like info about your question pack. You can place comment lines anywhere inside the file.  

Next lines contain questions (1 line = 1 question).  

The **first question** is **"What is the capital of Belgium?"**. Hint is **"Population: about 177 thousands"**. Question type is **"abcd"**. Answers are:
- A: Brussels
- B: Seoul
- C: Tokyo
- D: Paris

The correct answer is **"3"**, which means "C" (1=A, 2=B, 3=C, 4=D). There is no extra info, so no additional information will be shown after answering the question.  
The **second question** is **"Which cities are in France?"**. Hint is **"2 of the answers are correct"**. Question type is **"tf"** (true/false). Answers are:
- A: Paris
- B: London
- C: Warsaw
- D: Nantes

The answer key is **"tfft"**, which means that the first answer ("Paris") is **true**, the second and the third ones ("London" and "Warsaw") are **false**, and the fourth one ("Nantes") is **true**. There is no extra info, so no additional information will be shown after answering the question.

The two empty values after the question text in both questions are for multimedia content. You can leave them empty if you don't want to insert any images or videos in the question.