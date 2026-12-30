# README

This is a simple workflow for using ChatGPT's Codex to grade student handwritten submissions.

## Preparation Notes

1. I recommend installing **ChatGPT Desktop**. This is a application rather than the web browser version. 
2. Log into ChatGPT Desktop using Institutional Credentials. E.g. For Indiana University, this will be your username, passphrase, and duo login. 
3. In ChatGPT, you will want to toggle the viewer from"ChatGPT" to "Codex". 

## How To Get Started

1. Skim over `Handwritten_Grading_Workflow.md` and look at `In_Class_Answer_Book_Template.docx`. Other template materials are found in `assignment`. The Workflow provides instructions, including the prompt, to implement. You could try implementing the test assignment to get a feel for it.
2. Look at my `test assignment` folder (includes a README with better detail).
   1. 00_assignment_questions are the questions I would print and provide to students.
   2. In_Class_Answer_Book_Template2.docx is the printed sheet they would write their answers on. 
   3. 01_rubric.md is my rubric for Codex to score assignments.
   4. 02_roster.csv is the student roster I gave it with 3 hypothetical students.
   5. 03_scans_raw.pdf are scans of the 3 hypothetical student submissions.
   6. 04_page_layout.csv tells Codex what to expect on each student submission by page.
   7. 05_grading_output.csv is what codex returned to me after following the workflow and answering some questions to handle unexpected issues. **Don't give it this if you want to test this yourself.**