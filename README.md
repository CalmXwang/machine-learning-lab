# Machine learning lab

Four short experiments explore classification, regression and clustering. Each notebook can run independently.

| Experiment | What to look for |
| --- | --- |
| [Softmax regression](softmax.ipynb) | Train a three-class classifier with NumPy on the Palmer penguins data. Standardization uses only the training set. |
| [Backpropagation](diode-backprop.ipynb) | Implement the forward pass and gradients of a two-hidden-layer network for a noisy diode curve. |
| [Keras regression](diode-keras.ipynb) | Fit the synthetic current–voltage relationship with the Keras 3 PyTorch backend. |
| [K-means](kmeans.ipynb) | Follow each assignment and centroid update on eight two-dimensional points. |

![Softmax training loss](softmax.png)

The softmax run used 233 training examples and 100 held-out examples. It correctly classified 95 of the 100 test examples in this split. The [NumPy](diode-backprop.png) and [Keras](diode-keras.png) plots show fits to simulated training observations.

## Run

```sh
python -m pip install -r requirements.txt
jupyter lab
```

Open a notebook and run its cells in order. The softmax example reads the [penguins CSV](https://github.com/mwaskom/seaborn-data/blob/master/penguins.csv) over HTTPS. The other examples generate their input locally. The backpropagation example retains its original AI assistance note.
