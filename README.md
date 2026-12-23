# Iris Flower Classifier

## Project Overview
This project uses Machine Learning to classify Iris flowers into three species: Setosa, Versicolor, and Virginica.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Models Used
1. k-Nearest Neighbors (k-NN)
2. Decision Tree Classifier
3. Dummy Classifier (Baseline)

## Results

| Model | Accuracy |
|---|---:|
| Baseline | 33.33% |
| k-NN | 100% |
| Decision Tree | 96.67% |

## Confusion Matrices

### k-NN (Accuracy: 100%)
![k-NN Confusion Matrix](knn_confusion_matrix.png)

### Decision Tree (Accuracy: 96.67%)
![Decision Tree Confusion Matrix](dt_confusion_matrix.png)


##Conclusion

The k-NN model (k = 5) achieved the highest test accuracy of 100%, making it the best-performing model in this experiment. The Decision Tree achieved 96.67% accuracy, while the baseline achieved 33.33%. I chose k-NN because it correctly classified all the flowers in the test dataset. However, accuracy alone is not enough to evaluate a model, so metrics such as precision and recall are also important.

## How to Run
1. Open the notebook in Google Colab.
2. Run the cells from top to bottom.
3. View the model results and confusion matrices.
