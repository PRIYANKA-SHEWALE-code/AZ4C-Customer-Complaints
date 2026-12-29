# Research note (one page)

## 1. What I compared

How I measured: _how many labelled reviews I trained on, how many I kept aside to test on, and how I split them._

| Approach | Theme accuracy | Sentiment accuracy | Cost per 1,000 reviews (time, money) | Notes |
| --- | --- | --- | --- | --- |
| Keywords and rules | | | | |
| Trained model (which one?) | | | | |
| AI model (optional: which one?) | | | | |

## 2. Labels

_Did you use only the 600 labels? Did you label more, or use the unlabelled reviews another way? Did you find
wrong labels? What did that change?_

## 3. What I chose and why

_Two or three sentences: the trade-off between accuracy, cost and speed for 2,000 reviews a week._

## 4. Where it goes wrong

_Two or three real examples it gets wrong (sarcasm? Hinglish? two problems?) and why._

## 5. One number that shows it works

_For example: "theme accuracy 0.84 on 150 reviews it never saw"._
## Experimental Results

### Dataset

The dataset contains 600 labelled customer reviews. We divided the dataset into:

- Training data: 480 reviews (80%)
- Testing data: 120 reviews (20%)

### Approaches Compared

We compared two approaches:

1. **Keyword-Based Approach:** Uses predefined keywords and rules to identify complaint themes and sentiment.
2. **Machine Learning Approach:** Uses TF-IDF features and Logistic Regression to classify customer reviews.

### Evaluation Results

| Approach | Theme Accuracy | Sentiment Accuracy |
|---|---:|---:|
| Keyword-Based | 60% | 54.17% |
| Machine Learning | 85.83% | 90% |

### Classification Performance

**Theme Classification:**
- Accuracy: 85.83%
- Macro Precision: 0.83
- Macro Recall: 0.83
- Macro F1-score: 0.83

**Sentiment Classification:**
- Accuracy: 90%
- Macro Precision: 0.91
- Macro Recall: 0.84
- Macro F1-score: 0.87

### Observations

The machine learning approach performed better than the keyword-based approach for both theme and sentiment classification.

Keyword matching depends on predefined words and may fail when customers express similar complaints using different words.

The machine learning approach can learn patterns from labelled examples and classify a wider variety of customer reviews.

The sentiment model performed particularly well for negative reviews. However, neutral reviews were more difficult to identify, with a recall of 0.68.

### Limitations

- The dataset contains a limited number of labelled reviews.
- Sarcasm can be difficult to identify correctly.
- Hinglish and informal language can affect predictions.
- Some reviews contain multiple complaints.
- The model may not perform equally well on reviews from different sources.

### Conclusion

The experiments show that the machine learning approach performs better than the keyword-based approach on the given dataset.

Therefore, the machine learning approach is selected as the preferred classification approach based on the measured test results.



### Use of Unlabelled Reviews

The dataset contains approximately 900 unlabelled customer reviews. These reviews were not used to train or evaluate the models because they do not have ground-truth theme and sentiment labels.

The classification model is trained using the 600 labelled reviews. During weekly report generation, reviews without existing labels are passed through the trained classifier to obtain predicted themes and sentiments.

This allows unlabelled reviews to contribute to weekly complaint summaries without treating predicted labels as verified ground truth.

### Processing Time and Cost per 1,000 Reviews

We measured prediction time using Python's `perf_counter()` on the local machine.

| Approach | Prediction time per 1,000 reviews | Additional software/API cost |
|---|---:|---:|
| Keyword-based | 0.025 seconds | ₹0 |
| Machine learning | 0.2645 seconds | ₹0 |

The ML model training time was approximately 0.3677 seconds on the experiment's training dataset.

The prediction time per 1,000 reviews is estimated by scaling the measured prediction time on the 120-review test dataset.

Both approaches use local Python code and free libraries, so no paid API or software service was required. Hardware, electricity and internet costs are not included.

The keyword-based approach is faster, but the machine learning approach provides considerably better classification accuracy. Therefore, the ML approach is preferred for this project.