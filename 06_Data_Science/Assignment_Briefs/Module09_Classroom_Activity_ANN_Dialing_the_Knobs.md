**Classroom Activity 1:** Students identify and label the parts of a simple neural network diagram using the correct vocabulary.

[https://data-flair.training/blogs/wp-content/uploads/sites/2/2018/01/image-6.pngLinks to an external site.](https://data-flair.training/blogs/wp-content/uploads/sites/2/2018/01/image-6.png)

## Vocabulary

- Input layer
    
- Hidden layer(s)
    
- Output layer
    
- Neuron
    
- Weight
    
- Bias
    
- Activation function
    
- Loss function
    
- Gradient descent
    
- Backpropagation
    

**Classroom Activity 2: Students identify what this code does and identify the knobs to play with** 

# Import necessary libraries

import tensorflow as tf

from tensorflow.keras import layers, models, regularizers, optimizers

# Example dataset (MNIST digits)

(x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()

# Normalize and reshape data

x_train = x_train.reshape(-1, 28*28).astype("float32") / 255.0

x_test = x_test.reshape(-1, 28*28).astype("float32") / 255.0

# Define neural network model

model = models.Sequential([

    layers.Dense(128, activation='relu', input_shape=(784,),

                 bias_initializer='zeros',                # Bias term (learned offset)

                 kernel_regularizer=regularizers.l2(0.001)),  # L2 regularization

    layers.Dropout(0.2),                                 # Dropout regularization

    layers.Dense(10, activation='softmax')

])

# Define optimizer with custom learning rate

optimizer = optimizers.Adam(learning_rate=0.001)

# Compile model with loss function and optimizer

model.compile(optimizer=optimizer,

              loss='sparse_categorical_crossentropy',  # Loss function (cross-entropy)

              metrics=['accuracy'])

# Train model

model.fit(x_train, y_train,

          batch_size=64,   # Data per update

          epochs=5,        # Full dataset passes

          validation_data=(x_test, y_test))
         