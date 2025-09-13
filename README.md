# data-labeling-demo

A simple project to demonstrate **content/data annotation** for AI models.

Recruiters & engineers often ask: *“Have you done data labeling?”*.  
This repo shows clear examples of structured annotation work.

Sample dataset (`/data/images/`) with 30–50 items  
- Annotation file (`labels.csv`) with:
  - `filename`
  - `short_description`
  - `tags`
  - `category`
- Consistency guidelines (`/docs/guidelines.md`)  
- Quality check examples (peer-review notes)

- ```csv
filename,short_description,tags,category
img01.jpg,"Two people in a meeting room","people,meeting,office","business"
img02.jpg,"Cat on the windowsill","animal,cat,home","lifestyle"
