# Crack Detection in Concrete Surfaces

Using a dataset that was provided in class, contains images of concrete (walls, pavement, and decks) with some of the images containing a crack.

The dataset used is the SDNET2018 dataset which can downloaded from kaggle (https://www.kaggle.com/datasets/aniruddhsharma/structural-defects-network-concrete-crack-images).

### Clone the repository
```bash
git clone https://github.com/TrevorBloom/cmse381_proj.git
```
A custom function was created to read the data, this is done due to the organization of SDNET2018 dataset into seperate folders for each concrete type and crack status.

## Methhod 1

The first method used was a  simple logistic regression. The accuracy of the logistic regression may be deceptive. All three types of conrcrete were classified with an accuracy of at least 88%. It is important to keep in mind that all three types of concrete are majority uncracked. So if an algorithm call everything uncracked it will still appear to do well. The useful result here is the precision and recall of the regression. This shows us how moften the model is correct when it calssifies an image as cracked, as well as how many of the cracked images it captures. The results show us that the logistic regression is not capturing a large portion of the cracked images. Reflecting, as expected, that the model may not be very well suited for such an issue.


## Method 2

The second method used in the project is a CNN approach. Accuracy of this model is comparable to the logistic regression. Interestingly, The CNN actually performs worse by the precision and recall metrics. Indicating that the CNN is having a much worse time at capturing the cracked concrete than the logistic regression. The small number of cracked images is likely a factor in the models failing to capture the images. More data augmentation is probably needed to add more cracked data points to train on. Improvements can also be made to the CNN to increase performance on these metrics. 