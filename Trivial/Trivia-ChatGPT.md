# AI in Simple Mathematical Models
## From Scalars and Spaces to Neural Networks, CNNs, GPT and Attention

Artificial intelligence can look complicated because its mathematics is often presented through many layers of notation. But the basic operations are surprisingly approachable.

A neural network takes numerical information, transforms it through a sequence of functions, compares its output with a desired result, and adjusts its internal parameters. More advanced architectures introduce spatial structure, memory, recurrence, attention, and increasingly sophisticated ways of representing information.

We can understand much of this through a few fundamental ideas:

- Numbers represent individual values.
- Vectors represent collections of values or positions.
- Matrices transform vectors.
- Tensors organize multidimensional data.
- Functions transform one representation into another.
- Derivatives describe how transformations change.
- Neural networks combine transformations into learned models.
- Attention introduces relationships between different parts of the input.

This article begins with simple mathematical intuition, introduces AI through that intuition, and gradually develops the conventional mathematics. It also explores possible connections with Laegna mathematical ideas without confusing those interpretations with established mathematical definitions.

---

# Part I — Understanding Mathematical Space

## 1. A number, a position, and a field

The simplest mathematical object is a scalar: one number.

```text
5
```

A scalar can represent a temperature, a distance, a probability, a weight, or any other quantity that can be described by one value.

A vector is a collection of numbers:

```text
[1, 2, 3]
```

We can interpret it as a position in three-dimensional space:

- X = 1
- Y = 2
- Z = 3

Or it can represent three independent properties of an object.

The important distinction is that a vector is not inherently a physical position. It is an ordered collection of components. Its interpretation depends on the mathematical model.

A matrix is a two-dimensional collection of numbers:

```text
[1  2  3]
[4  5  6]
```

A matrix can represent a transformation, a collection of measurements, or relationships between two groups of values.

A tensor generalizes this idea to multiple dimensions.

For example:

| Object | Mathematical shape | Example |
| --- | --- | --- |
| Scalar | `()` | One value |
| Vector | `(3)` | Three values |
| Matrix | `(2, 3)` | Two rows, three columns |
| 3D tensor | `(2, 3, 4)` | Two groups of 3 × 4 values |
| 4D tensor | `(batch, channels, height, width)` | A batch of images |

The word *tensor* has a more specific meaning in advanced mathematics and physics, where transformation laws matter. In deep learning, the word is commonly used for multidimensional numerical arrays.

### Tensor shape and tensor values

A tensor has two important aspects:

1. Its shape: how its dimensions are organized.
2. Its values: the numbers stored at those positions.

For example, a tensor with shape `(2, 3)` contains six values:

```python
[
    [1, 2, 3],
    [4, 5, 6]
]
```

Changing its values does not necessarily change its shape. Changing its shape may reorganize the same values into a different arrangement.

This distinction is essential in AI.

The shape determines how operations can be applied. The values carry the actual numerical information.

A neural network often transforms values while preserving some dimensions, but it can also change the shape of its representation.

## 2. Tensor fields: values distributed through space

A tensor is not necessarily a field.

A field is a function that assigns a value to every position in some domain.

For example, temperature throughout a room can be represented as a scalar field:

$$
T(\mathbf{x})=T(x,y,z)
$$

A velocity field assigns a vector to each position:

$$
\mathbf{v}(\mathbf{x})=\begin{bmatrix}v_x(\mathbf{x})\\\\v_y(\mathbf{x})\\\\v_z(\mathbf{x})\end{bmatrix}
$$

A tensor field assigns a tensor to each position.

In physical sciences, fields describe how quantities are distributed through space and how they relate to their surroundings.

In deep learning, tensors usually represent finite collections of data rather than continuous physical fields. Nevertheless, the field analogy is useful: a network can learn a mapping in which each input position or feature receives a transformed representation.

Consider an image. Each pixel has a position and one or more numerical values. A convolutional network can process local neighborhoods and construct feature maps that describe patterns across the image.

A feature map can be understood as a learned field of responses.

### A simple conceptual diagram

```mermaid
flowchart TD
    A["Input positions"] --> B["Values at each position"]
    B --> C["Local transformations"]
    C --> D["Feature field"]
    D --> E["Higher-level representation"]

    classDef input fill:#dceeff,stroke:#3677aa,color:#17324d
    classDef process fill:#fff0d9,stroke:#b87922,color:#49300c
    classDef output fill:#dcf4df,stroke:#38844b,color:#183d22

    class A,B input
    class C process
    class D,E output
```

## 3. Linear space: movement with constant velocity

Imagine an object moving in a straight line.

If it moves at a constant speed, its position changes linearly with time.

$$
x(t)=x_0+vt
$$

Here:

- `x(t)` is its position at time `t`.
- `x₀` is its initial position.
- `v` is its velocity.

Velocity describes the rate of change of position:

$$
v=\frac{dx}{dt}
$$

If velocity remains constant, the object moves through equal distances during equal time intervals.

This is the simplest form of motion.

The same mathematical idea appears in many computational systems. A linear transformation changes a vector through multiplication and addition:

$$
\mathbf{y}=W\mathbf{x}+\mathbf{b}
$$

Here:

- `x` is the input vector.
- `W` is a weight matrix.
- `b` is a bias vector.
- `y` is the output vector.

The matrix changes the scale, orientation, or combination of input dimensions. The bias shifts the result.

This is called an affine transformation.

A neural network uses such transformations as its basic building blocks.

## 4. Acceleration: how velocity changes

Velocity tells us how quickly position changes.

Acceleration tells us how quickly velocity changes.

$$
a=\frac{dv}{dt}
$$

Equivalently:

$$
a=\frac{d^2x}{dt^2}
$$

If acceleration is constant, position follows a quadratic relationship:

$$
x(t)=x_0+v_0t+\frac{1}{2}at^2
$$

The distinction is important:

- Position describes where something is.
- Velocity describes how position changes.
- Acceleration describes how velocity changes.

We can extend this idea to higher derivatives, which describe further changes in the behavior of a function.

This gives us a useful hierarchy:

| Level | Mathematical quantity | Interpretation |
| --- | --- | --- |
| Position | `x` | State or location |
| Velocity | `dx/dt` | First change |
| Acceleration | `d²x/dt²` | Change of the first change |
| Jerk | `d³x/dt³` | Change of acceleration |

In neural networks, derivatives are used to calculate how sensitive the output is to changes in the input or parameters.

They do not necessarily represent physical time or physical acceleration.

However, the analogy is useful: a first derivative describes a local direction of change, while a second derivative describes how that direction changes.

## 5. Linear, logarithmic and exponential spaces

Not every useful representation grows linearly.

Consider the sequence:

```text
1, 2, 3, 4, 5, 6, 7, 8
```

The values increase by a constant amount.

Now consider:

```text
1, 2, 4, 8, 16, 32, 64
```

Each value doubles.

This is exponential growth.

$$
y=2^x
$$

The inverse operation is the logarithm:

$$
x=\log_2(y)
$$

A logarithm changes multiplicative growth into additive growth.

For example:

$$
\log_2(8)=3
$$

The number 8 is three doublings away from 1.

This gives us three useful ways to describe the same values:

- Linear representation: measure the values directly.
- Exponential representation: describe repeated multiplication.
- Logarithmic representation: measure the number of multiplicative steps.

### Why logarithms matter in AI

AI systems frequently encounter quantities with very different scales.

Examples include:

- Probabilities close to zero.
- Large numerical differences.
- Products of many probabilities.
- Very large or very small measurements.
- Exponentially growing numbers of possible combinations.

Logarithms help make these quantities computationally manageable.

For example, multiplying probabilities becomes addition in logarithmic space:

$$
\log(ab)=\log(a)+\log(b)
$$

This is one reason logarithms appear in probability, information theory, and machine learning.

## 6. Square-root space and lower-accelerative representations

A square-root transformation is another way to change how values are distributed.

$$
y=\sqrt{x}
$$

Its inverse is:

$$
x=y^2
$$

The square-root function grows more slowly than a linear function for sufficiently large positive values.

For example:

| Input | Square root |
| --- | --- |
| 1 | 1 |
| 4 | 2 |
| 9 | 3 |
| 16 | 4 |
| 25 | 5 |
| 100 | 10 |
| 10000 | 100 |

The transformation compresses large values.

It can be useful when the original data contains a large dynamic range.

In statistics, square-root transformations are sometimes used to stabilize variance or make distributions easier to analyze.

In geometry, changing coordinates can also change the apparent spacing between values.

### A simple hierarchy of representations

We can compare several transformations:

$$
f(x)=x
$$

$$
g(x)=\sqrt{x}
$$

$$
h(x)=\log(x)
$$

$$
k(x)=e^x
$$

Each function changes the numerical scale differently.

A transformed coordinate system may make certain relationships easier to study. But changing coordinates does not automatically make a system linear, remove curvature, or simplify every derivative.

The correct transformation depends on the structure of the problem.

### Lower-accelerative and higher-accelerative intuition

We can use the following conceptual language:

- Linear space: values progress at a constant rate.
- Lower-accelerative space: growth is compressed relative to linear growth.
- Higher-accelerative space: growth becomes progressively faster.
- Logarithmic space: multiplicative growth is represented through additive steps.

These are useful descriptive terms, but they are not standard mathematical categories with universal definitions.

They can nevertheless help us reason about how a representation changes the scale of a system.

## 7. Projection into everyday life

The same mathematical ideas appear in ordinary human experience.

| Experience | Mathematical analogy |
| --- | --- |
| Walking at a steady speed | Constant velocity |
| Running faster | Positive acceleration |
| Slowing down | Negative acceleration |
| Learning a skill | Gradual parameter adjustment |
| Recognizing a familiar pattern | Feature representation |
| Remembering through association | Distributed representation |
| Focusing on relevant information | Attention |
| Becoming overwhelmed by too many inputs | Limited processing capacity |

These are analogies, not claims that human psychology is literally a neural-network equation.

The distinction is useful because it lets us borrow mathematical intuition without pretending that a human mind and an artificial neural network are identical systems.

---

# Part II — The Simplified Mathematics of AI

## 8. AI as a chain of functions

A neural network can be understood as a sequence of mathematical functions.

Suppose we have an input `i` and three transformations:

- `f1`
- `f2`
- `f3`

The output is the result of applying them one after another.

$$
o=f_3(f_2(f_1(i)))
$$

This is function composition.

Each function receives the output of the previous function.

A simple neural network might look like this:

```mermaid
flowchart LR
    A["Input"] --> B["Function 1"]
    B --> C["Function 2"]
    C --> D["Function 3"]
    D --> E["Output"]

    classDef input fill:#dceeff,stroke:#3677aa,color:#17324d
    classDef hidden fill:#fff0d9,stroke:#b87922,color:#49300c
    classDef output fill:#dcf4df,stroke:#38844b,color:#183d22

    class A input
    class B,C,D hidden
    class E output
```

A neural network is not necessarily a simple chain. Some architectures contain branches, loops, skip connections, and attention links.

But function composition remains one of the most important ways to understand their operation.

## 9. Weights and biases

A basic neural layer applies a matrix transformation and adds a bias.

$$
\mathbf{z}=W\mathbf{x}+\mathbf{b}
$$

The matrix `W` contains learned weights.

The bias `b` shifts the result.

Consider a simple one-dimensional example:

$$
z=3x+2
$$

If the input is 4:

$$
z=3(4)+2=14
$$

The weight determines how strongly the input contributes. The bias determines the offset.

A neural network learns these values by adjusting them during training.

### Why matrices?

Suppose an input has three values:

$$
\mathbf{x}=\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
$$

And the output has two values.

The transformation can use a matrix with two rows and three columns:

$$
W=\begin{bmatrix}w_{11}&w_{12}&w_{13}\\w_{21}&w_{22}&w_{23}\end{bmatrix}
$$

The result is a two-dimensional output vector.

$$
\mathbf{y}=W\mathbf{x}+\mathbf{b}
$$

Each output is a weighted combination of the input values.

This is the basic structure of a fully connected neural layer.

## 10. Activation functions: introducing non-linearity

A matrix transformation alone is linear, or affine when a bias is included.

A neural network made only from linear transformations can be simplified into one equivalent linear transformation.

That would severely limit its ability to model complex relationships.

Activation functions introduce non-linearity.

One of the simplest is ReLU:

$$
\operatorname{ReLU}(x)=\max(0,x)
$$

It returns zero for negative values and leaves positive values unchanged.

For example:

| Input | ReLU output |
| --- | --- |
| -5 | 0 |
| -1 | 0 |
| 0 | 0 |
| 2 | 2 |
| 7 | 7 |

A neural layer can therefore be written as:

$$
\mathbf{h}=\operatorname{ReLU}(W\mathbf{x}+\mathbf{b})
$$

The activation function changes the representation after the linear transformation.

Other common activation functions include:

**Sigmoid**

$$
\sigma(x)=\frac{1}{1+e^{-x}}
$$

**Hyperbolic tangent**

$$
\tanh(x)=\frac{e^x-e^{-x}}{e^x+e^{-x}}
$$

**GELU**

$$
\operatorname{GELU}(x)=x\Phi(x)
$$

Here, `Φ` is the cumulative distribution function of the standard normal distribution.

Different activations have different mathematical properties and practical uses.

## 11. Learning: adjusting the model

A neural network needs a way to measure whether its output is good.

This is done using a loss function.

Suppose the desired output is `y` and the predicted output is `ŷ`.

A simple squared-error loss is:

$$
L=(y-\hat{y})^2
$$

If the prediction is close to the desired value, the loss is small.

If the prediction is far away, the loss is large.

The model learns by adjusting its parameters to reduce this loss.

A simple gradient-descent update is:

$$
\theta_{\text{new}}=\theta_{\text{old}}-\eta\nabla_\theta L
$$

Where:

- `θ` represents the model parameters.
- `L` is the loss.
- `∇θ L` is the gradient of the loss with respect to the parameters.
- `η` is the learning rate.

The gradient describes the direction in parameter space in which the loss increases most rapidly.

The update moves in the opposite direction.

### Backpropagation

Backpropagation is the method used to calculate gradients through a network.

It applies the chain rule of calculus.

For a composition of functions:

$$
y=f(g(x))
$$

The derivative is:

$$
\frac{dy}{dx}=\frac{df}{dg}\frac{dg}{dx}
$$

This makes it possible to calculate how a change in an early layer affects the final output.

Backpropagation is not literal backward reasoning. It is an efficient mathematical procedure for calculating derivatives through a computational graph.

### The backgradient analogy

We can think of the gradient as a kind of mathematical tension.

The model has a current state, and the loss function describes how far that state is from the desired behavior.

The gradient indicates how the parameters should change to reduce that discrepancy.

This analogy can be useful, but the gradient is not a physical force. It is a vector of partial derivatives.

---

# Part III — More Complex Neural Architectures

## 12. Convolutional neural networks

A convolutional neural network (CNN) is designed to process data with spatial or local structure.

Images are a natural example.

A simple image contains:

- Height.
- Width.
- Color channels.

A CNN applies small filters across local regions of the image.

A convolution combines nearby values with learned weights.

For a two-dimensional input, a simplified convolution can be written as:

$$
Y(i,j)=\sum_m\sum_n X(i-m,j-n)K(m,n)
$$

Where:

- `X` is the input image or feature map.
- `K` is a filter.
- `Y` is the output feature map.

The filter is moved across the input, calculating a response at each position.

### What does a filter learn?

A filter may learn to respond to:

- Edges.
- Corners.
- Textures.
- Repeating patterns.
- More complex local structures.

Later layers combine these patterns into higher-level features.

A CNN can therefore transform raw pixels into increasingly abstract representations.

### CNN architecture

```mermaid
flowchart TD
    A["Input image"] --> B["Convolution"]
    B --> C["Activation"]
    C --> D["Pooling or downsampling"]
    D --> E["Further convolution layers"]
    E --> F["Feature representation"]
    F --> G["Classifier or output"]

    classDef input fill:#dceeff,stroke:#3677aa,color:#17324d
    classDef process fill:#fff0d9,stroke:#b87922,color:#49300c
    classDef output fill:#dcf4df,stroke:#38844b,color:#183d22

    class A input
    class B,C,D,E,F process
    class G output
```

### Translation equivariance

Convolution has an important property: translation equivariance.

If the input pattern moves, the corresponding feature response tends to move with it.

This does not mean that a CNN automatically recognizes an object regardless of its position, scale, rotation, or perspective.

Pooling, data augmentation, architecture design, and training can improve robustness to such variations, but they do not guarantee complete invariance.

### Why CNNs are efficient

A fully connected layer can connect every input pixel to every output feature.

A convolutional layer instead uses local filters shared across many positions.

This reduces the number of parameters and exploits spatial structure.

It is especially useful when nearby input values are related.

## 13. Recurrent neural networks

A recurrent neural network (RNN) processes sequences.

Unlike a simple feed-forward network, it maintains a state that is updated as new input arrives.

A simplified recurrent equation is:

$$
\mathbf{h}_t=f(W_x\mathbf{x}_t+W_h\mathbf{h}_{t-1}+\mathbf{b})
$$

Where:

- `xₜ` is the current input.
- `hₜ₋₁` is the previous hidden state.
- `hₜ` is the new hidden state.
- `Wₓ` and `Wₕ` are learned matrices.

This structure allows information from earlier inputs to influence later processing.

RNNs have been used for:

- Language modeling.
- Speech processing.
- Time-series prediction.
- Sequential classification.

However, ordinary RNNs can struggle to preserve information across long sequences.

Architectures such as LSTM and GRU introduce gating mechanisms to improve this behavior.

## 14. Transformers and GPT

Transformers are neural-network architectures built around attention mechanisms.

They became especially important in language modeling.

GPT stands for Generative Pre-trained Transformer.

A GPT model processes text as a sequence of tokens.

A token may be:

- A complete word.
- Part of a word.
- A punctuation mark.
- A special token.

The input text is converted into numerical token IDs and then into vectors called embeddings.

Each token receives a vector representation.

The Transformer processes these representations through multiple layers.

A simplified GPT pipeline is:

```mermaid
flowchart TD
    A["Text input"] --> B["Tokenization"]
    B --> C["Token embeddings"]
    C --> D["Positional information"]
    D --> E["Transformer blocks"]
    E --> F["Output projection"]
    F --> G["Next-token probabilities"]
    G --> H["Selected next token"]
    H --> I["Generated text"]

    classDef input fill:#dceeff,stroke:#3677aa,color:#17324d
    classDef process fill:#fff0d9,stroke:#b87922,color:#49300c
    classDef output fill:#dcf4df,stroke:#38844b,color:#183d22

    class A,B input
    class C,D,E,F process
    class G,H,I output
```

### Autoregressive generation

GPT typically predicts the next token based on previous tokens.

$$
P(x_t\mid x_1,x_2,\ldots,x_{t-1})
$$

The model generates a sequence by repeatedly predicting the next token.

$$
P(x_1,\ldots,x_n)=\prod_{t=1}^{n}P(x_t\mid x_1,\ldots,x_{t-1})
$$

The model does not need to predict an entire paragraph in one operation. It can generate one token at a time.

### Training and inference

These are two different processes.

**Training**

The model processes examples, calculates a loss, and adjusts its parameters.

**Inference**

The trained model receives input and generates output using its current parameters.

Fine-tuning is an additional training process that adjusts an already trained model.

It is not simply a small fractional movement of the model's function. It is an optimization process over model parameters.

### The model as a function

A simplified conceptual notation is:

$$
\operatorname{Answer}=\operatorname{Model}(\operatorname{Question})
$$

A more complete model includes context and generation settings:

$$
\operatorname{Answer}=\operatorname{Generate}(\operatorname{Model},\operatorname{Context},\operatorname{Question})
$$

This is a conceptual representation, not the exact internal computation.

---

# Part IV — Attention Networks

## 15. Why attention is needed

A basic neural network processes information through layers.

An RNN processes information sequentially.

But language contains relationships that are not limited to neighboring words.

Consider:

> The animal did not cross the road because it was tired.

To interpret the sentence, a model must relate different parts of the text.

The word "it" refers to an earlier concept.

Attention allows a model to calculate relationships between different positions in a sequence.

Instead of processing each position only through a fixed sequence of local operations, attention creates weighted connections between positions.

## 16. Self-attention and cross-attention

There are two important forms.

**Self-attention**

A sequence attends to itself.

Each token can calculate its relationship with other tokens in the same sequence.

**Cross-attention**

One sequence attends to another sequence.

For example, a decoder may attend to representations produced by an encoder.

This is useful in tasks involving two different streams of information.

Examples include:

- Text attending to image features.
- A decoder attending to encoded input.
- One modality attending to another modality.

## 17. Queries, keys and values

The central mathematical idea of Transformer attention uses three projections:

- Query (Q)
- Key (K)
- Value (V)

Each input representation is transformed into these three vectors.

$$
Q=XW_Q,\quad K=XW_K,\quad V=XW_V
$$

The query represents what a position is looking for.

The key represents what a position offers for matching.

The value contains the information that can be passed forward.

The model compares queries with keys to calculate relevance scores.

$$
S=QK^T
$$

The scores are scaled by the square root of the key dimension.

$$
S_{\text{scaled}}=\frac{QK^T}{\sqrt{d_k}}
$$

A softmax function converts these scores into normalized weights.

$$
A=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)
$$

Finally, these weights are applied to the values.

$$
\operatorname{Attention}(Q,K,V)=AV
$$

Combining the expressions gives the standard scaled dot-product attention equation:

$$
\boxed{\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V}
$$

This is the central attention operation.

## 18. Understanding the attention matrix

The attention matrix describes how strongly each position attends to every other position.

For a sequence of four tokens, the attention matrix has four rows and four columns.

$$
A=\begin{bmatrix}a_{11}&a_{12}&a_{13}&a_{14}\\a_{21}&a_{22}&a_{23}&a_{24}\\a_{31}&a_{32}&a_{33}&a_{34}\\a_{41}&a_{42}&a_{43}&a_{44}\end{bmatrix}
$$

Each row describes the attention distribution for one token.

For example, a token may assign:

- High attention to a nearby token.
- High attention to a related noun.
- Moderate attention to a verb.
- Low attention to unrelated information.

The actual values are learned and calculated dynamically from the input representations.

### Causal masking

GPT must not use future tokens when predicting the next token.

A causal mask prevents a position from attending to later positions.

For example, a sequence with four tokens has this permitted structure:

```text
1  0  0  0
1  1  0  0
1  1  1  0
1  1  1  1
```

The zero entries indicate connections that are blocked.

This makes the model autoregressive: each position can use the current and previous tokens, but not future tokens.

## 19. Multi-head attention

One attention mechanism learns one set of query, key, and value projections.

Multi-head attention uses several attention heads in parallel.

Each head can learn a different type of relationship.

$$
\operatorname{head}_i=\operatorname{Attention}(Q_i,K_i,V_i)
$$

The outputs are concatenated and projected into a final representation.

$$
\operatorname{MultiHead}(Q,K,V)=\operatorname{Concat}(\operatorname{head}_1,\ldots,\operatorname{head}_h)W_O
$$

This allows the network to represent several relationship patterns simultaneously.

A head may learn to focus on local grammatical relationships, while another may respond to longer-distance dependencies. These are possible learned behaviors, not fixed roles assigned to heads.

## 20. A Transformer block

A Transformer block combines attention with additional transformations.

A simplified structure is:

```mermaid
flowchart TD
    A["Input representation"] --> B["Multi-head attention"]
    B --> C["Residual connection"]
    A --> C
    C --> D["Normalization"]
    D --> E["Feed-forward network"]
    E --> F["Residual connection"]
    D --> F
    F --> G["Normalization"]
    G --> H["Output representation"]

    classDef input fill:#dceeff,stroke:#3677aa,color:#17324d
    classDef attention fill:#f2e3ff,stroke:#8153a5,color:#39204d
    classDef process fill:#fff0d9,stroke:#b87922,color:#49300c
    classDef output fill:#dcf4df,stroke:#38844b,color:#183d22

    class A input
    class B attention
    class C,D,E,F,G process
    class H output
```

The exact order and normalization arrangement depend on the Transformer architecture.

The main components are:

- Attention: relationships between positions.
- Residual connections: preserve and combine earlier representations.
- Normalization: stabilize numerical behavior.
- Feed-forward layers: transform each position's representation.

Repeated Transformer blocks allow the model to construct increasingly complex representations.

## 21. Attention as a relationship network

Attention can be interpreted as a dynamic relationship matrix.

For each input position, the model calculates how strongly it should use information from other positions.

This is different from a traditional fixed matrix transformation.

A traditional linear layer transforms a vector using learned weights.

Attention calculates input-dependent weights between positions.

The attention matrix changes according to the current input.

This is one of the central reasons Transformers are so flexible.

The relationship structure is not completely fixed in advance. It is calculated dynamically from the representations.

### Attention diagram

```mermaid
flowchart TD
    A["Input token representations"] --> B["Query projection"]
    A --> C["Key projection"]
    A --> D["Value projection"]
    B --> E["Query-key comparison"]
    C --> E
    E --> F["Attention weights"]
    F --> G["Weighted value combination"]
    D --> G
    G --> H["Updated representations"]

    classDef input fill:#dceeff,stroke:#3677aa,color:#17324d
    classDef relation fill:#f2e3ff,stroke:#8153a5,color:#39204d
    classDef process fill:#fff0d9,stroke:#b87922,color:#49300c
    classDef output fill:#dcf4df,stroke:#38844b,color:#183d22

    class A input
    class B,C,D,E,F relation
    class G process
    class H output
```

---

# Part V — More Models and Their Mathematical Structure

## 22. Autoencoders

An autoencoder learns to compress information and reconstruct it.

It contains two main parts:

- Encoder: transforms input into a smaller representation.
- Decoder: reconstructs the original input from that representation.

$$
\mathbf{z}=f_{\text{encoder}}(\mathbf{x})
$$

$$
\hat{\mathbf{x}}=f_{\text{decoder}}(\mathbf{z})
$$

The model is trained to make the reconstructed output similar to the original input.

$$
L=\|\mathbf{x}-\hat{\mathbf{x}}\|^2
$$

Autoencoders are used for:

- Dimensionality reduction.
- Feature learning.
- Noise reduction.
- Anomaly detection.
- Representation learning.

## 23. Variational autoencoders

A variational autoencoder (VAE) learns a probability distribution over latent representations.

Instead of encoding an input into one fixed vector, it learns parameters of a distribution.

$$
q_\phi(\mathbf{z}\mid\mathbf{x})=\mathcal{N}(\boldsymbol{\mu},\operatorname{diag}(\boldsymbol{\sigma}^2))
$$

A latent vector can then be sampled from that distribution.

$$
\mathbf{z}=\boldsymbol{\mu}+\boldsymbol{\sigma}\odot\boldsymbol{\epsilon}
$$

Here, `ε` is sampled from a standard normal distribution.

This allows the model to learn a structured latent space suitable for generating new samples.

## 24. Generative adversarial networks

A generative adversarial network (GAN) uses two competing networks:

- Generator: produces synthetic data.
- Discriminator: attempts to distinguish synthetic data from real data.

The generator improves by learning to produce outputs that the discriminator cannot easily distinguish from real examples.

This creates an adversarial learning process.

GANs have been used for image generation, image translation, and other generative tasks.

## 25. Diffusion models

Diffusion models learn to generate data by reversing a gradual noise process.

During training, noise is added to data at different levels.

The model learns to predict or remove the noise.

A simplified forward process is:

$$
\mathbf{x}_t=\sqrt{\bar{\alpha}_t}\mathbf{x}_0+\sqrt{1-\bar{\alpha}_t}\boldsymbol{\epsilon}
$$

Where:

- `x₀` is the original data.
- `xₜ` is the noisy data at step `t`.
- `ε` is random noise.
- `ᾱₜ` controls the noise schedule.

During generation, the model starts with noise and progressively produces structured data.

Diffusion models are widely used in image generation and other generative applications.

## 26. Graph neural networks

A graph neural network (GNN) processes data represented as nodes and relationships.

A graph contains:

- Nodes: objects or entities.
- Edges: relationships between objects.
- Node features: numerical representations of each object.

A simplified message-passing operation is:

$$
\mathbf{h}_v^{(l+1)}=\operatorname{Update}\left(\mathbf{h}_v^{(l)},\operatorname{Aggregate}\left(\{\mathbf{h}_u^{(l)}:u\in\mathcal{N}(v)\}\right)\right)
$$

Each node updates its representation using information from neighboring nodes.

This is useful for:

- Social networks.
- Molecular structures.
- Knowledge graphs.
- Recommendation systems.
- Relational data.

## 27. Comparing architectures

| Architecture | Main structure | Typical use |
| --- | --- | --- |
| Perceptron | Weighted inputs | Basic classification |
| MLP | Stacked dense layers | General prediction |
| CNN | Local filters | Images and spatial data |
| RNN | Recurrent state | Sequential data |
| LSTM / GRU | Gated recurrent state | Longer sequence dependencies |
| Transformer | Attention and feed-forward layers | Language and multimodal processing |
| Autoencoder | Compression and reconstruction | Representation learning |
| VAE | Probabilistic latent space | Generative modeling |
| GAN | Generator and discriminator | Synthetic data generation |
| Diffusion | Iterative denoising | Image and media generation |
| GNN | Graph message passing | Relational structures |

These architectures are not mutually exclusive. Modern systems frequently combine several of them.

---

# Part VI — A More Mathematical Description of the Simplified Syntax

## 28. From intuitive notation to conventional mathematics

We can now summarize the basic mathematical vocabulary.

| Simplified symbol | Conventional interpretation |
| --- | --- |
| `x` | Scalar or input value |
| `x⃗` | Vector |
| `W` | Weight matrix |
| `b` | Bias |
| `T` | Tensor |
| `f(x)` | Function applied to input |
| `Δx` | Change in a variable |
| `v` | Velocity or first derivative |
| `a` | Acceleration or second derivative |
| `∇` | Gradient operator |
| `J` | Jacobian matrix |
| `L` | Loss function |
| `θ` | Model parameters |

The same symbol can have different meanings in different mathematical contexts. Always define the interpretation before using it.

## 29. Function composition and network structure

A neural network can be described as a composition of functions.

$$
f(x)=f_n\circ f_{n-1}\circ\cdots\circ f_2\circ f_1(x)
$$

Each function represents a computational stage.

A simple layer can be written as:

$$
f_i(x)=\phi_i(W_ix+b_i)
$$

Where `φᵢ` is an activation function.

The complete network is therefore a composition of affine transformations and nonlinear functions.

This gives us a compact mathematical description of deep learning.

## 30. Derivatives and the Jacobian

For a scalar function, the derivative measures its local rate of change.

$$
f'(x)=\frac{df}{dx}
$$

For a vector-valued function, we use the Jacobian matrix.

Suppose:

$$
\mathbf{y}=f(\mathbf{x})
$$

The Jacobian contains the partial derivatives of each output component with respect to each input component.

$$
J_{ij}=\frac{\partial y_i}{\partial x_j}
$$

For a small change in the input, the output change can be approximated using the Jacobian:

$$
\Delta\mathbf{y}\approx J\Delta\mathbf{x}
$$

This is a local linear approximation.

It is one of the most important ideas in neural-network optimization.

## 31. Gradients and parameter space

A model can have millions or billions of parameters.

All parameters together form a high-dimensional vector.

$$
\boldsymbol{\theta}=(\theta_1,\theta_2,\ldots,\theta_n)
$$

The loss function depends on these parameters.

$$
L=L(\boldsymbol{\theta})
$$

The gradient contains one derivative for each parameter.

$$
\nabla_{\boldsymbol{\theta}}L=\left(\frac{\partial L}{\partial\theta_1},\ldots,\frac{\partial L}{\partial\theta_n}\right)
$$

Gradient descent updates all parameters according to their respective derivatives.

$$
\boldsymbol{\theta}_{t+1}=\boldsymbol{\theta}_t-\eta\nabla_{\boldsymbol{\theta}}L
$$

This is the mathematical basis of many training algorithms.

## 32. Coordinate transformations

A mathematical object can be represented using different coordinate systems.

Suppose we transform a variable:

$$
y=g(x)
$$

Then the derivative with respect to the new coordinate follows the chain rule.

$$
\frac{df}{dy}=\frac{df}{dx}\frac{dx}{dy}
$$

This matters because the numerical behavior of a function can look different under different coordinate systems.

A transformation can compress, expand, or redistribute values.

However, it does not change the underlying mathematical object when performed correctly and interpreted consistently.

This is an important distinction for any attempt to develop alternative mathematical notation.

## 33. Fractional iteration of functions

Ordinary function iteration applies a function repeatedly.

$$
f^2(x)=f(f(x))
$$

$$
f^3(x)=f(f(f(x)))
$$

The notation `fⁿ` usually means repeated composition, not ordinary exponentiation.

A fractional iteration would seek a function that represents a fractional number of composition steps.

For example, one might seek a function `g` satisfying:

$$
g(g(x))=f(x)
$$

This is related to functional roots and fractional iteration.

Such constructions are mathematically interesting, but they are not automatically defined for every function.

They require suitable mathematical conditions and methods.

A notation such as `f^0.5` should therefore be treated as a proposed operation until its definition and properties are established.

## 34. Exponential and logarithmic transformations

The exponential and logarithmic functions are inverses over their appropriate domains.

$$
y=e^x
$$

$$
x=\ln(y)
$$

Their derivatives are:

$$
\frac{d}{dx}e^x=e^x
$$

$$
\frac{d}{dx}\ln(x)=\frac{1}{x}
$$

These relationships explain why exponential and logarithmic representations appear so often in probability, optimization, and neural networks.

For example, the softmax function converts a vector of scores into normalized positive values.

$$
\operatorname{softmax}(z_i)=\frac{e^{z_i}}{\sum_j e^{z_j}}
$$

The outputs sum to one and can be interpreted as a probability distribution.

## 35. Tensor dimensions and computational cost

The shape of a tensor determines how much data an operation processes.

For example, multiplying a matrix of shape `(m, n)` by a matrix of shape `(n, p)` produces a matrix of shape `(m, p)`.

$$
(m\times n)(n\times p)=(m\times p)
$$

The approximate number of scalar multiplications is:

$$
O(mnp)
$$

For square matrices of dimension `n`, this becomes:

$$
O(n^3)
$$

A dense matrix-vector multiplication requires approximately:

$$
O(n^2)
$$

This distinction is important when reasoning about AI resource requirements.

The number of parameters, memory consumption, and computational cost do not always scale in the same way.

For example, a dense square weight matrix has approximately `n²` parameters, while multiplying it by a vector costs approximately `n²` operations.

Transformer attention also has a sequence-length cost that is approximately quadratic in the number of tokens for standard full self-attention.

The exact resource requirements depend on the architecture, implementation, precision, hardware, and optimization methods.

---

# Part VII — Laegna-Compatible Interpretations

## 36. A second notation for the same mathematical structures

Laegna mathematics explores alternative ways to organize mathematical relationships, including linear, logarithmic, exponential, and octave-based representations.

These ideas can be used to develop an alternative notation for describing AI systems.

The important principle is to distinguish three levels:

1. Established mathematics: definitions and operations already accepted in conventional mathematics.
2. Laegna notation: alternative symbols or organizational conventions for describing mathematical structures.
3. Laegna hypotheses: proposed extensions that require formal definitions and testing.

This separation allows us to explore new mathematical structures without confusing notation with proof.

## 37. Linear and exponential representations

A conventional neural layer is:

$$
\mathbf{y}=W\mathbf{x}+\mathbf{b}
$$

The same operation can be described conceptually as a transformation of an input space into an output space.

The weight matrix determines the linear transformation, while the bias determines the translation.

If a Laegna representation describes one space as linear and another as exponential, it should specify the mapping between them.

For example:

$$
y=e^x
$$

And its inverse:

$$
x=\ln(y)
$$

This gives a conventional mathematical foundation for discussing exponential and logarithmic spaces.

## 38. Internal and external representations

A neural network has internal representations that are not directly identical to the original input.

For example:

- The external input may be text.
- The internal representation may be a sequence of embedding vectors.
- The output may be a probability distribution over tokens.

We can describe this as a mapping between external and internal spaces.

$$
\mathbf{z}=f_{\text{encode}}(\mathbf{x})
$$

$$
\mathbf{y}=f_{\text{decode}}(\mathbf{z})
$$

This is a useful connection to Laegna concepts of internal and external space.

However, the terms should be defined explicitly for each application. They are not universal names for specific neural-network layers.

## 39. Dual-zero and mathematical interpretation

Some Laegna ideas explore the interpretation of zero and its relationship to opposing or complementary states.

In conventional vector algebra, zero is the additive identity:

$$
\mathbf{x}+\mathbf{0}=\mathbf{x}
$$

It is also the additive inverse of itself:

$$
\mathbf{0}=-\mathbf{0}
$$

A Laegna interpretation may introduce additional distinctions between types or roles of zero.

That can be useful as a conceptual or formal extension, but it must not be confused with ordinary vector-space zero unless the algebraic structure is explicitly defined.

For AI, such an extension could be explored through:

- Neutral states.
- Missing information.
- Opposing feature values.
- Balanced representations.
- Complementary states.

These are possible research directions, not established properties of neural networks.

## 40. Backpropagation as a transformed-space problem

The gradient depends on the coordinate system used to describe the model.

Suppose a model uses parameters `θ`, but we introduce new coordinates `u`.

$$
\boldsymbol{\theta}=g(\mathbf{u})
$$

The gradient in the new coordinates follows the chain rule.

$$
\nabla_{\mathbf{u}}L=J_g^T\nabla_{\boldsymbol{\theta}}L
$$

Here, `Jg` is the Jacobian of the coordinate transformation.

This means that changing the representation of parameters also changes the numerical form of the gradient.

A transformed coordinate system might improve optimization in some circumstances, but it can also make optimization worse.

The result must be evaluated mathematically and experimentally.

## 41. Octaves and hierarchical representations

A neural network builds representations through successive transformations.

Early layers may represent simple patterns, while later layers represent more abstract combinations.

This creates a useful analogy with hierarchical or octave-based organization.

For example:

```mermaid
flowchart TD
    A["Raw data"] --> B["Basic features"]
    B --> C["Combined patterns"]
    C --> D["Higher-level structures"]
    D --> E["Abstract representation"]
    E --> F["Prediction"]

    classDef base fill:#dceeff,stroke:#3677aa,color:#17324d
    classDef middle fill:#fff0d9,stroke:#b87922,color:#49300c
    classDef high fill:#e9def8,stroke:#8153a5,color:#39204d
    classDef result fill:#dcf4df,stroke:#38844b,color:#183d22

    class A,B base
    class C,D middle
    class E high
    class F result
```

This diagram illustrates increasing abstraction.

It does not mean that a neural network literally implements Laegna octaves.

To establish such a relationship, one would need to define the octave structure mathematically and show how the neural-network operations correspond to it.

---

# Part VIII — Practical Implementation

## 42. A neural layer in Python

The following example demonstrates a simple neural layer using NumPy.

```python
import numpy as np

def relu(x):
    return np.maximum(0, x)

# Three input features.
x = np.array([1.0, 2.0, 3.0])

# Two output features, three input features.
W = np.array([
    [0.2, 0.4, 0.1],
    [0.5, 0.3, 0.7]
])

b = np.array([0.1, -0.2])

# Linear transformation.
z = W @ x + b

# Non-linear activation.
y = relu(z)

print("Input:", x)
print("Linear output:", z)
print("Activated output:", y)
```

The essential operation is:

```python
z = W @ x + b
```

This is matrix multiplication followed by addition.

The activation function introduces non-linearity.

## 43. A simplified attention operation

We can also implement scaled dot-product attention using NumPy.

```python
import numpy as np

def softmax(x, axis=-1):
    x = x - np.max(x, axis=axis, keepdims=True)
    exp_x = np.exp(x)
    return exp_x / np.sum(exp_x, axis=axis, keepdims=True)

def attention(Q, K, V):
    d_k = K.shape[-1]

    scores = Q @ K.T
    scores = scores / np.sqrt(d_k)

    weights = softmax(scores, axis=-1)

    return weights @ V, weights

# Four tokens, each represented by three values.
X = np.array([
    [1.0, 0.0, 1.0],
    [0.0, 1.0, 0.0],
    [1.0, 1.0, 0.0],
    [0.0, 0.0, 1.0]
])

# Simplified example: use the same representation for Q, K and V.
output, weights = attention(X, X, X)

print("Attention weights:")
print(weights)

print("Output:")
print(output)
```

A real Transformer learns separate query, key, and value projections.

The example uses the same input for all three to make the mathematical structure easier to see.

## 44. The same ideas in PyTorch

A basic neural layer in PyTorch can be written as:

```python
import torch
import torch.nn as nn

layer = nn.Linear(3, 2)
activation = nn.ReLU()

x = torch.tensor([[1.0, 2.0, 3.0]])

y = activation(layer(x))

print(y)
```

PyTorch handles the underlying tensor operations and supports automatic differentiation.

A model can calculate its gradients using:

```python
loss.backward()
```

The gradients are then used by an optimizer:

```python
optimizer.step()
```

The mathematical ideas remain the same, even when the software handles the numerical details.

---

# Conclusion — From Simple Mathematics to Artificial Intelligence

Artificial intelligence is built from mathematical operations that become powerful when combined.

A scalar provides a value. A vector organizes values. A matrix transforms vectors. A tensor organizes multidimensional data. A function maps one representation into another.

Derivatives describe how these transformations change. Gradients allow models to adjust their parameters. Activation functions introduce non-linearity, allowing networks to represent more complex relationships.

CNNs exploit local spatial structure. RNNs process sequences through recurrent state. Transformers use attention to calculate relationships between different positions. GPT uses these mechanisms to predict and generate sequences of tokens.

Other architectures extend the same foundations into compression, probability, adversarial learning, diffusion, and graph-based relationships.

The mathematical structure is not mysterious:

- Data is represented numerically.
- Functions transform the representation.
- Parameters determine the behavior of those functions.
- Loss measures the difference between prediction and target.
- Gradients provide directions for adjustment.
- Training changes the parameters.
- Inference uses the learned parameters to produce outputs.

Laegna mathematics can offer another way to organize and interpret these structures through alternative notation and ideas about linear, logarithmic, exponential, and hierarchical spaces.

The productive approach is to keep conventional mathematics clear while exploring new representations as explicit extensions.

The goal is not to make AI mathematics unnecessarily complicated. It is to find the simplest representation that preserves the important structure—and then build more advanced ideas from it.
