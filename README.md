# Training Program Experiment

Works out whether two new versions of a company training course beat the current one, using a test with 593 employees at six offices.

**[Read the full analysis](training_experiment.ipynb)**

## Key results

- **Choose Program A.** It raised both test scores: about 14 points on proficiency and 12 on applications, out of 100.
- **Program B only did half the job.** Proficiency rose about 18 points, but the 3-point change in applications could be chance.
- **The obvious comparison was misleading.** Two offices kept the current course, and their proficiency gains were 14 points apart. Program A looked 6 or 18 points better depending on which one it was compared with.
- **Comparing each office with its own past fixed that.** The conclusion also held in four follow-up checks, with Program A's effect between 9 and 14 points.
- **Roll it out in stages.** Only two offices tried each program, so the direction is clearer than the exact size.

![Change in average gain at each office](images/change_by_office.png)

## Method

1. Compare the programs directly and find out why that comparison is unreliable
2. Build a history for each office from 166 past course completions
3. Measure each program's effect with difference-in-differences, adjusted for starting scores
4. Rerun the model four ways, including one that accounts for scores already rising before the test
5. Cluster by office, since people in the same office are not fully independent

## Files

- `training_experiment.ipynb`: the analysis with code, charts, and results
- `images/`: the charts

The data came with a course and is not shared publicly, so the results are saved in the notebook. To rerun it, place `nls_experiment.csv`, `nls_enrollment.csv`, `nls_assessments.csv`, and `nls_employees.csv` in a folder named `data`.

## About

Built by Trace Hess from a team case in GBA 474, Advanced Analytics-Driven Decisions, at Simon Business School, University of Rochester. The analysis here is my own, and my team's final recommendation was based on it. The case and data were provided by the course, taught by Elizabeth Mohr.

**Tools:** Python, pandas, statsmodels, matplotlib
