### **Support Vector Machine (SVM) Plant Disease Classifier**

#### **1. Overview**
A Support Vector Machine (SVM) is a powerful supervised learning algorithm used for binary classification. In this project, we apply SVM to classify plants as either **healthy** or **diseased** based on features extracted from images.

#### **2. What is SVM?**
Support Vector Machine (SVM) is a type of machine learning algorithm designed to classify data by finding the best hyperplane that separates different classes. In the case of image classification, SVM helps differentiate between two categories (e.g., healthy and diseased plants) by learning from labeled examples.

**Why use SVM?**
- **Effective for binary classification**: SVM is ideal when we have two distinct classes (like healthy vs. diseased).
- **Works well with high-dimensional data**: Image feature data, such as color histograms, can be high-dimensional, and SVM efficiently handles such data.
- **Robust to overfitting**: SVM can work well even with limited sample sizes, as long as the data is well-separated.

#### **3. Installation:**
Before running the code, ensure that the following Python libraries are installed:

```bash
pip install opencv-python scikit-learn numpy matplotlib seaborn
```

- **OpenCV (`opencv-python`)**: For loading and processing the plant images.
- **scikit-learn**: For implementing the SVM algorithm and evaluating the model.
- **numpy**: For handling numerical data.
- **matplotlib and seaborn**: For visualizing results (confusion matrix, ROC curve).

#### **4. How to Run:**

1. **Prepare the Dataset:**
   - Organize your dataset into two folders: one containing images of healthy plants (e.g., `healthy_plants`) and another for diseased plants (e.g., `diseased_plants`).
   
2. **Update Image Paths:**
   In the provided code, update the paths to your image folders:
   ```python
   healthy_image_folder = 'path_to_healthy_images'
   diseased_image_folder = 'path_to_diseased_images'
   ```

3. **Run the Python Script:**
   Save the code in a `.py` file (e.g., `svm_plant_classifier.py`) and execute it from the terminal:
   ```bash
   python svm_plant_classifier.py
   ```

4. **Visual Output:**
   After running the code, you will see:
   - **Confusion Matrix**: A graphical representation of the correct and incorrect predictions.
   - **ROC Curve**: A graph showing the trade-off between sensitivity (true positive rate) and specificity (false positive rate).

#### **5. Example Output:**

Upon successful execution, the script will output metrics like **accuracy**, and graphical results such as the confusion matrix and the ROC curve, which help evaluate the model’s performance in distinguishing between healthy and diseased plants.