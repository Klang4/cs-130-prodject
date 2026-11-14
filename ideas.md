# Project Ideas

## School Scores
https://corgis-edu.github.io/corgis/csv/school_scores/

- Which state had the highest average math SAT score in 2005?
- How did New York's average math SAT score change over time?

## Graduates
https://corgis-edu.github.io/corgis/csv/graduates/

- Which major had the highest average salary in 2010?
- Which major had the most graduates in 2010?

## How I would answer one question

To find which state had the highest average math SAT score in 2005, I would loop through the School Scores data and only check rows where the year is 2005. I would keep track of the highest average math SAT score and the state it belongs to. Whenever I find a higher score, I would update both. After the loop, I would print the state and its score.