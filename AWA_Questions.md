# Module questions

## Introduction

<table width="100%">
<tr>
<th width="30%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>question</td>
<td>This bean allows to create or edit a question.</td>
</tr>
<tr>
<td>answer</td>
<td>This bean allows to create or edit an answer.</td>
</tr>
<tr>
<td>questionList</td>
<td>This list bean represents the list of questions.</td>
</tr>
<tr>
<td>questionInfo</td>
<td>This list bean represents the list of questions.</td>
</tr>
<tr>
<td>questionVote</td>
<td>The vote bean that allows to vote for a question.</td>
</tr>
<tr>
<td>questionTagSearch</td>
<td>The question tag search bean.</td>
</tr>
<tr>
<td>questionTagCloud</td>
<td>The list of tags associated with question entities.</td>
</tr>
<tr>
<td>questionTags</td>
<td>The question tag editor bean.</td>
</tr>
<tr>
<td>answerVote</td>
<td>The vote bean that allows to vote for an answer.</td>
</tr>
</table><h3>Permissions</h3><table width="100%">
<tr>
<th width="20%" align="left">Name</th>
<th width="10%" align="left">Name</th>
<th width="70%" align="left">Description</th>
</tr>
<tr>
<td>question-create</td>
<td>awa_workspace</td>
<td></td>
</tr>
<tr>
<td>question-edit</td>
<td>awa_question</td>
<td>Grant the edit permission to author only</td>
</tr>
<tr>
<td>question-delete</td>
<td>awa_question</td>
<td>Grant the delete permission to author only</td>
</tr>
<tr>
<td>answer-create</td>
<td>awa_question</td>
<td></td>
</tr>
<tr>
<td>answer-edit</td>
<td>awa_answer</td>
<td>Grant the edit permission to author only</td>
</tr>
<tr>
<td>answer-delete</td>
<td>awa_answer</td>
<td>Grant the delete permission to author only</td>
</tr>
<tr>
<td>answer-accept</td>
<td>awa_answer</td>
<td>The question author is the only one who can accept an answer.</td>
</tr>
<tr>
<td>answer-edit</td>
<td>awa_answer</td>
<td></td>
</tr>
</table>

<h4>AWA.Questions.Models.Question_Info</h4><p>The list of questions.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the question identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>title</td>
<td>the question title.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the question creation date.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>description</td>
<td>the question short description.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>rating</td>
<td>the question rating.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>answer_count</td>
<td>the number of answers.</td>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>author_id</td>
<td>the author's identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author_name</td>
<td>the author's name.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author_email</td>
<td>the author's email.</td>
</tr>
</table>



<h4>AWA.Questions.Models.Question_Display_Info</h4><p>The list of questions.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the question identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>title</td>
<td>the question title.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the question creation date.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>edit_date</td>
<td>the question edit date.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>description</td>
<td>the question description.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>rating</td>
<td>the question rating.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>user_rating</td>
<td>the question rating as voted by the current user.</td>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>author_id</td>
<td>the author's identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author_name</td>
<td>the author's name.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author_email</td>
<td>the author's email.</td>
</tr>
</table>



<h4>AWA.Questions.Models.Answer_Info</h4><p>The list of answers.</p><table width="100%">
<tr>
<th width="15%" align="left">Type</th>
<th width="15%" align="left">Ada</th>
<th width="20%" align="left">Name</th>
<th width="50%" align="left">Description</th>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>id</td>
<td>the answer identifier.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>create_date</td>
<td>the answer creation date.</td>
</tr>
<tr>
<td></td>
<td>Date</td>
<td>edit_date</td>
<td>the answer edit date.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>answer</td>
<td>the answer description.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>rank</td>
<td>the answer rank.</td>
</tr>
<tr>
<td></td>
<td>Integer</td>
<td>user_rating</td>
<td>the question rating as voted by the current user.</td>
</tr>
<tr>
<td></td>
<td>Identifier</td>
<td>author_id</td>
<td>the author's identifier.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author_name</td>
<td>the author's name.</td>
</tr>
<tr>
<td></td>
<td>String</td>
<td>author_email</td>
<td>the author's email.</td>
</tr>
</table>




## Model
![](images/awa_questions_model.png)


----
[Generated by Dynamo](https://github.com/stcarrez/dynamo) from *awa-questions.ads*
