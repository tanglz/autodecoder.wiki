# Environment
### Tensorflow
Tensorflow only supports the 64-bit version of Python

Tensorflow only supports Python 3.5 to 3.8

if not, when you install TensorFlow, it will come to an error, as follows: "Could not find a version that satisfies the requirement TensorFlow"

# Datasets
### tensorflow_datasets
`ds, info = tfds.load('mnist', split='train', with_info=True)`
