# Applied AI Solutions for Business and Technology<br>
**Vishnu Vardhan Pachunoori**<br>
**CIS 5523 | Machine Learning Portfolio | Fall 2026**<br>

## Reflection<br>

At the beginning of this course, I thought of machine learning mainly as a way to make predictions. Working through seven projects helped me understand that the quality of a model depends just as much on how data is prepared, how experiments are designed, and how the results are interpreted. The California housing project introduced me to this process through regression, cross-validation and hyperparameter search. The reported root mean squared error (RMSE) ranged from approximately $68,648 for linear regression to $42,107 for randomized search, although the evaluation methods differ. This made the value of comparing and tuning models tangible.<br>

The classification assignment changed how I think about accuracy. My digit-3 classifier recorded 95.83% accuracy but only 65.54% recall, showing that a high overall score can hide missed positive cases. The support vector machine project helped me understand the importance of feature scaling and the difference between linear and nonlinear decision boundaries. In the decision tree project, I explored overfitting, visualized decision rules and saw how majority voting across 1,000 trees improved recorded test accuracy from 85.95% for the tuned single tree to 87.30% for the ensemble.<br>

Dimensionality reduction helped me distinguish between preserving variance and preserving local structure. Principal Component Analysis (PCA) provided a useful approach to reducing feature complexity, while t-distributed Stochastic Neighbor Embedding (t-SNE) produced more distinct digit clusters in the visualization exercise. The neural network project introduced me to learning rates, validation loss, early stopping, checkpoints and TensorBoard. The final saved MNIST evaluation recorded 97.54% test accuracy.<br>

My strongest project was natural language processing (NLP), because it combined data preparation, numerical feature representation, model training and evaluation in a practical application. The SMS spam classifier achieved 99.01% recorded test accuracy, but the confusion matrix also revealed ten missed spam messages and one legitimate message incorrectly flagged as spam. This reinforced the importance of examining the actual mistakes rather than relying on a single metric.<br>

These experiences developed my skills in Python, Google Colab, data preprocessing, feature scaling, model selection, hyperparameter tuning, cross-validation, visualization, and interpretation of precision, recall, F1-score and receiver operating characteristic area under the curve (ROC-AUC). They also prepared me to approach real-world machine learning problems such as housing valuation, fraud detection, customer churn prediction, document classification and spam filtering. In a business setting, I would also consider the costs of different prediction errors, data privacy, fairness and ongoing model monitoring before deploying a solution.<br>

## AI Statement<br>

I used generative AI as a programming and learning assistant throughout the coursework. As documented in my notebooks, AI helped generate Python code for the digit-3 classification task, clarify feature scaling and kernelized support vector machines, troubleshoot execution errors and missing imports, create decision tree visualizations, configure TensorBoard, and organize technical explanations and reflections. In the NLP assignment, AI also assisted with notebook organization, drafting and explaining code, and interpreting evaluation results. I used Google Colab to run the code and examine the outputs. I recognize that AI-generated code and explanations can contain mistakes, and I am responsible for reviewing the work, understanding its limitations and accurately reporting the results. Generative AI also assisted in compiling and drafting this portfolio from my submitted project materials.<br>

## Projects completed in this course<br>

| Project | Focus and recorded outcomes | Project file |
| --- | --- | --- |
| Project 1 Chapter 1: Machine Learning Review | California housing regression; linear regression, decision trees, random forests and search-based tuning. | [Word document](https://docs.google.com/document/d/1dAFCFE5hOiRqAY8_TfC94m57g2nRFDm5/edit) |
| Project 2 Chapter 3: Classification | MNIST digit classification; digit-3 accuracy 95.83%, precision 91.11%, recall 65.54%, F1 76.24%, ROC-AUC 0.9599 (cross-validation predictions). | [Colab notebook](https://colab.research.google.com/drive/1MEOIyBqaZum9r9Z0xen5AGpyq916Y5Uv) |
| Project 3 Chapter 5: Support Vector Machines | Wine classification, feature scaling, linear and kernelized SVMs, model tuning and predicted-versus-actual visualization. | [Colab notebook](https://colab.research.google.com/drive/1hEWX3mGG8PoRBUDk6bGOZyPQzxq7UhSg) |
| Project 4 Chapter 6: Decision Trees | Moons dataset, grid search and a 1,000-tree majority-vote ensemble; 87.30% recorded test accuracy. | [Colab notebook](https://colab.research.google.com/drive/1X9xsBKmaqbTiChhP2PWuH_EbRP3CeQ2p) |
| Project 5 Chapter 8: Dimensionality Reduction | PCA, t-SNE, LLE, MDS and LDA; comparison of feature reduction, runtime and digit visualizations. | [Colab notebook](https://colab.research.google.com/drive/1er23pkmMe1zNQ3SqJAY-AaS7xjqIDs8e) |
| Project 6 Chapter 10: Artificial Neural Networks | TensorFlow/Keras, learning rate experiments, early stopping, checkpoints and TensorBoard; 97.54% recorded MNIST test accuracy. | [Colab notebook](https://colab.research.google.com/drive/1OWehoaNipHSFyR1WCmPaKOutSUnBSA-F) |
| Project 7 Chapter 16: Natural Language Processing | SMS spam classification, tokenization, Bag-of-Words, TF-IDF and Keras; 99.01% recorded test accuracy. | [Colab notebook](https://colab.research.google.com/drive/1WaPwgZ3QNclXU_K6cpMgQ4MBioxxLaJA) |

*Results are taken from saved assignment outputs; metrics across different datasets and evaluation protocols are not directly comparable.*<br>

## Link to the Project Notebooks<br>

[View all seven projects on Google Drive — AI_For_Business](https://drive.google.com/drive/folders/1zX0W7q6db0AJoC0YNz4uZTqc08SqWrCx?usp=drive_link)<br>

## Tools and technologies<br>

Python, Google Colaboratory, NumPy, pandas, Matplotlib, scikit-learn, TensorFlow, Keras and TensorBoard.<br>
