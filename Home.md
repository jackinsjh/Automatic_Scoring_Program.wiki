# Presentation Youtube Link
https://youtu.be/Y7ib7HPLcys

# Developers
* Shon Jae Ho  
Gachon Univ.  
sohnjaeho@naver.com
* Park Seo Yun  
Gachon Univ.  
sally9476@naver.com
<hr/>

# Motivation
An automatic scoring project has been launched to help professors, teachers, part-timers and assistant teachers.
<hr/>

# Brief Description of Project: **Overall flow**
![](https://user-images.githubusercontent.com/44600155/85230779-6ccb1d00-b42d-11ea-96e6-1ee972ef708f.png)

### Details of Overall Flow
![](https://user-images.githubusercontent.com/44600155/85230814-bc114d80-b42d-11ea-96cf-87d2b9ad4ba3.png)
First of all, there is the same test paper that many students took.
And then there's the answer sheet, and there's the metadata that's processed the answer sheet.
If you combine this with the algorithm, all the students' scores will come out.
<hr/>

# Brief Description of Project: **Technologies**
![](https://user-images.githubusercontent.com/44600155/85230741-37beca80-b42d-11ea-8ea1-607a8027bb3a.png)
<hr/>

# Brief Description of Project: **How to process picture**
1. Enter the number of questions
2. Input unmarked test paper
3. Designate 4 edges of the paper by clicking it
4. Paper normalized
5. Input each problem’s metadata
6. Designate each problem choice’s area by dragging,After that, press corresponding key to determine whether it must be checked or unchecked.
7. Calculate the difference between normalized marked/unmarked paper and grade! 
8. (option) Show the picture of marking so that the grader can grade descriptive problems
9. Figure out the result
<hr/>

# Used Techniques: **OpenCV**
1. Resize
2. Get clicked / Dragged coordinates
3. Grayscale
4. GaussianBlur
5. Compare marked/unmarked papaers (SSIM index comparison)
6. Normalize difference image by threshold

# Used Techniques: **QtDesigner**
1. Generate the '.ui' extension file
2. Convert to '.py' extension file
3. Merge the '.py' extension file (front-end) with back-end file.

# Used Techniques: **pytesseract**
1. Resize
2. Grayscale
3. GaussianBlur (Smoothing)
4. Result of text file
<hr/>

# Program Architecture
![](https://user-images.githubusercontent.com/43871679/85834472-62fb3e00-b7ce-11ea-9985-66bb799b1178.PNG)
<hr/>

# Documentation
![](https://user-images.githubusercontent.com/44600155/85230714-fa5a3d00-b42c-11ea-8fd4-2d05120cb618.png)
Go to see the details... https://github.com/jackinsjh/Automatic_Scoring_Program/wiki/Documentation
<hr/>