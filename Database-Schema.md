# Entity Relationship Diagram

![schema-with-hashedPass](https://user-images.githubusercontent.com/66559149/163726582-d67013aa-2007-4f47-9f55-fde71d416608.png)

## users
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>username</td>
<td>string</td>
<td>not null, unique</td>
</tr>
<tr>
<td>hashedPassword</td>
<td>string.binary</td>
<td>not null, unique</td>
</tr>
<tr>
<td>email</td>
<td>string</td>
<td>not null, unique</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## questions
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>content</td>
<td>text</td>
<td>not null</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>title</td>
<td>string</td>
<td>not null</td>
</tr>
</tbody>
</table>

## answers
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>content</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>questionId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## comments
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>questionId</td>
<td>integer</td>
<td>nullable, unique, foreign key</td>
</tr>
<tr>
<td>answerId</td>
<td>integer</td>
<td>nullable, unique, foreign key</td>
</tr>
<tr>
<td>content</td>
<td>string</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## question_votes

<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>questionId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>isUpvote</td>
<td>boolean</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## answer_votes

<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>answerId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>isUpvote</td>
<td>boolean</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>

## comment_votes
<table role="table">
<thead>
<tr>
<th>column name</th>
<th>data type</th>
<th>details</th>
</tr>
</thead>
<tbody>
<tr>
<td>id</td>
<td>integer</td>
<td>not null, primary key</td>
</tr>
<tr>
<td>userId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>commentId</td>
<td>integer</td>
<td>not null, unique, foreign key</td>
</tr>
<tr>
<td>isUpvote</td>
<td>boolean</td>
<td>not null</td>
</tr>
<tr>
<td>created_at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
<tr>
<td>updated-at</td>
<td>timestamp</td>
<td>not null</td>
</tr>
</tbody>
</table>
