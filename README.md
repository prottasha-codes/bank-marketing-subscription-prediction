# Bank Marketing Subscription Prediction

If a bank can call only 10% of its customers, who should it call first?

This East West University CSE303 group project uses 45,211 historical UCI Bank Marketing records to rank customers by their likelihood of subscribing to a term deposit.

**My contribution** was training logistic regression models in Python, comparing L1 and L2 regularization through four expanding validation folds, and evaluating the ranked list under fixed call budgets.

[Explore the notebook](Bank_Marketing.ipynb)

## Results on later records

We reserved the last 9,043 records for testing. The model used 11 customer and prior campaign attributes. We excluded duration because a manager cannot know how long a call will last before dialing.

| Call budget | Records | Subscribers | Subscription rate | Lift |
|---|---:|---:|---:|---:|
| Top 5% | 453 | 324 | 71.52% | 2.26x |
| Top 10% | 905 | 637 | 70.39% | 2.23x |
| Top 20% | 1,809 | 1,105 | 61.08% | 1.93x |

![Historical subscription rates for all test records and the top decile](ranking.png)

The selected L1 model (C = 10) achieved average precision of 0.5482. At a 0.5 threshold it detected only 6.23% of subscribers. The subscription rate rose from 6.73% during development to 31.58% in testing. A future campaign would need fresh calibration and a controlled trial to measure additional subscriptions caused by calls.

Section 15 separately compares a majority baseline, logistic regression, decision tree, random forest and linear SVM using a stratified split and five-fold validation. It includes a paired McNemar test and a retrospective duration experiment.

## Reproduce the analysis

1. Download [Bank Marketing from UCI](https://archive.ics.uci.edu/dataset/222/bank+marketing) and extract bank.zip. Place the original bank-full.csv beside the notebook without changing row order.
2. In a Python 3.14 virtual environment, run the commands below.
3. Choose Restart Kernel and Run All Cells in Jupyter.

~~~bash
python -m pip install -r requirements.txt
python -m notebook Bank_Marketing.ipynb
~~~

## Credits

Group members were Shaad Ibne Salim, Nourin Samiha Ahana, Prottasha Saha and Maisa Mahjabin.

Dataset by S. Moro, P. Rita and P. Cortez (2014). [UCI Machine Learning Repository](https://doi.org/10.24432/C5K306).
