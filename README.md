This project is is machine learning project , I have done the classification for a dataset of the SMS spam detection model.

And tyied to make the model to catch the spam sms or not spam.

I have tried three types of algorighm 
1. Linear_SVM (Linear Support Vector machine)
2. Logistical Regression
3. Naive Bayes

and finally desided to use the best performing model which is SVM. which given me the best result on test data.

Logistical regrassion also performed well but this is below the SVM.

Naive Bayes
  precision: on train data = 100.00%, on test data = 100.00%
  recall: on train data = 78.88%, on test data = 66.07%
  f1: on train data = 88.19%, on test data = 79.54%
-----------------------------------------------------------------
Logistical Regression
  precision: on train data = 95.07%, on test data = 91.43%
  recall: on train data = 98.84%, on test data = 94.11%
  f1: on train data = 96.91%, on test data = 92.67%
------------------------------------------------------------------
Linear_SVM
  precision: on train data = 99.47%, on test data = 96.69%
  recall: on train data = 100.00%, on test data = 92.86%
  f1: on train data = 99.73%, on test data = 94.71%
-------------------------------------------------------------------


then finally I select the SVM algo for this model is best.
