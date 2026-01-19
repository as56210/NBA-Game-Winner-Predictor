# NBA Game Winner Predictor

This NBA game winner predictor is a machine learning model that predicts the winner of an NBA matchup based on Dean Oliver's Four Factors.
The Four Factor's consist of Effective Field Goal Percentage (eFG%), Turnover Rate (TOV%), Offensive Rebounding Rate (ORB%), and Free Throw Rate (FTR).

I used logistic regression for my prediction model. The main focus was to see the probability of the home team winning.

For the most up-to-date predictions, you'll need to download the latest version of the dataset and rerun the cells.

### Dataset

The dataset (TeamStatistics.csv) was downloaded from Kaggle, which can be found here: https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores/data?select=TeamStatistics.csv

### Tools Used

- Pandas
- Scikit Learn
- Logistic Regression


### How to Run
- If you want to run this file on the web, you can use Google Colab and click "Run All" to run all cells.


- If you have VSCode:
    - install Jupyter extension
    - select a Kernel
    - select "Run All" in the top tool bar


- After running the cells, the program will ask the user for a home team and an away team.
- After the teams have been entered, the probabilities will be shown at the bottom of the notebook.



### ChatGPT was used to make this project.


### MIT License for dataset that was used

Released under MIT License

Copyright (c) 2013 Mark Otto.

Copyright (c) 2017 Andrew Fong.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.