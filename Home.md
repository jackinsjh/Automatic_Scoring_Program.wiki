# Motivation
An automatic scoring project has been launched to help professors, teachers, part-timers and assistant teachers.

# Brief Description of Project: Overall flow
When you take a photo of the test paper and enter the test information,
we will inform you of the result of scoring!

First of all, there is the same test paper that many students took.
And then there's the answer sheet, and there's the metadata that's processed the answer sheet.
If you combine this with the algorithm, all the students' scores will come out.

# Brief Description of Project: Technologies
### - python
![](https://user-images.githubusercontent.com/44600155/85230486-7c496680-b42b-11ea-8053-a4d8b67ab3a7.jpg)
### - openCV
![](https://user-images.githubusercontent.com/44600155/85230523-ca5e6a00-b42b-11ea-9a47-a36c783a7248.png)
### - Tesseract OCR
![](https://user-images.githubusercontent.com/44600155/85230515-b7e43080-b42b-11ea-9dc7-f64ecaabd019.png)
### - pyqt5
![](https://user-images.githubusercontent.com/44600155/85230506-a3a03380-b42b-11ea-9728-ccf87318a79a.png)

# Brief Description of Project: How to process picture
1. Enter the number of questions
2. Input unmarked test paper
3. Designate 4 edges of the paper by clicking it
4. Paper normalized
5. Input each problem’s metadata
6. Designate each problem choice’s area by dragging,After that, press corresponding key to determine whether it must be checked or unchecked.
7. Calculate the difference between normalized marked/unmarked paper and grade! 
8. (option) Show the picture of marking so that the grader can grade descriptive problems
9. Figure out the result

# Used Techniques: OpenCV
1. Resize
2. Get clicked / Dragged coordinates
3. Grayscale
4. GaussianBlur
5. Compare marked/unmarked papaers (SSIM index comparison)
6. Normalize difference image by threshold

# Used Techniques: QtDesigner
1. Generate the '.ui' extension file
2. Convert to '.py' extension file
3. Merge the '.py' extension file (front-end) with back-end file.

# Used Techniques: pytesseract
1. Resize
2. Grayscale
3. GaussianBlur (Smoothing)
4. Result of text file

# Program Architecture
questionNumInput (Get number of programs)
blankPaperInput (Input blank test paper and wrap it)
ProblemSetting (Input metadata of each problem)
ASP (Get test papers, evaluate)

# Documentation
Sphinx -> pdocs
“Worth checking out if Sphinx is too complicated”