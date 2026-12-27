# PROJECTS Deep Learning
AT&T Spam Detector 🕵️‍♀️

<img width="1000" height="411" alt="image" src="https://github.com/user-attachments/assets/e74d20d4-914f-464c-bc73-362ef316d035" />

# Company's Description 📇

AT&T Inc. is an American multinational telecommunications holding company headquartered at Whitacre Tower in Downtown Dallas, Texas. It is the world's largest telecommunications company by revenue and the third largest provider of mobile telephone services in the U.S. As of 2022, AT&T was ranked 13th on the Fortune 500 rankings of the largest United States corporations, with revenues of $168.8 billion! 😮
Project 🚧

One of the main pain point that AT&T users are facing is constant exposure to SPAM messages.

AT&T has been able to manually flag spam messages for a time, but they are looking for an automated way of detecting spams to protect their users.
Goals 🎯

The  goal is to build a spam detector, that can automatically flag spams as they come based solely on the sms' content.
Scope of this project 🖼️

To complete this project, your team should:

    Write a notebook that runs preprocessing and trains one or more deep learning models in order to predict the spam or ham nature of the sms
    State the achieved performance clearly

## Results :

### Model : TF-idf + LogisticRegression

              precision    recall  f1-score   support

           0       0.99      0.99      0.99       966
           1       0.94      0.93      0.94       149

    accuracy                           0.98      1115
    macro avg      0.96      0.96      0.96      1115
    weighted avg   0.98      0.98      0.98      1115

### Model : Token + BERT

    Epoch	Training Loss	Validation Loss	Accuracy	F1	   Precision     Recall
    1	       No log	     0.044056	0.991928	0.969492	0.979452	0.959732
    2	       0.046400	     0.049553	0.992825	0.972789	0.986207	0.959732
    3	       0.046400	     0.051031	0.991928	0.969492	0.979452	0.959732

### Model : Token + Distilbert

    Step	Training Loss	Validation Loss	Accuracy	F1	Precision	Recall
     100	      No log	    0.037020	0.992825	0.972973	0.979592	0.966443
     200	      No log	    0.042922	0.993722	0.976109	0.993056	0.959732
     300	      No log	    0.052514	0.990135	0.963211	0.960000	0.966443
     400	      No log	    0.045507	0.992825	0.972789	0.986207	0.959732
     500	     0.018000  	    0.043396	0.993722	0.976271	0.986301	0.966443
     600	      0.018000	    0.044621	0.994619	0.979592	0.993103	0.966443
     700	      0.018000	    0.041759	0.993722	0.976271	0.986301	0.966443
     800	      0.018000	    0.041118	0.994619	0.979592	0.993103	0.966443
