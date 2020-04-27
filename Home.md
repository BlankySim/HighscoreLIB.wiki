# Welcome to the HighscoreLIB wiki!

# Important information to know before using

* The functions of the libray are ment to be used with arrays of **Score** structure of **10 slots**.

* The functions of the libray use the **`namespace highscore`**

* Both the Score structure and the array of scores are allready declared and defined to be used.


   ![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot.png)


* Before using any of the functions on the library, you have to initialize de scoreList array with the **`InitList()`** function. **Otherwhise, the other functions won't be available to be used**.

   ![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot2.png)

The slots will be filled with **Empty** names and scores of **0**.

# Functions


* **`WriteInPosition()`**: this function takes as parameters the list itself, a position of the list, a new name to be placed and it correspondent score. It writes the new name and score in the position indicated as parameter. **If there is a score allready in that position it will be overwrited**.
![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot3.png)



* **`DeletePosition()`**: this function takes as parameters the list itself and a position of the list. It will erase any score placed in the indicated position. The erased slot will contain a **Empty** name and a score of **0**.

     ![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot4.png)



* **`DeleteAll()`**: this function only takes the list as parameter. It will erase all the slots in the list and replace them with **Empty** names and scores of **0**.
 
     ![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot5.png)




* **`EnterNewScore()`**: this function takes as parameters the list itself, a new name to be placed and it correspondent score. It will write the new name and scores in the first **Empty** slot it finds. If there's not any **Empty** slot, it will be placed in the score list erasing the lowest score.

   ![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot6.png)



* **`GetHighestScore()`**: it only takes the list as parameter and it returns the highest score structure in the list.

   ![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot7.png)



* **`GetPositionScore()`**: it takes the list and a postition as parameters. This function will return the score structure placed in the indicated position.

   ![](https://github.com/BlankySim/HighscoreLIB/blob/master/Images/ScreenShot8.png)