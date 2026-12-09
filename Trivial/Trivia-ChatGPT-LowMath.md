# AI in Simple Mathematical Models
## From Visual Geometry and Fields to Neural Networks, CNNs, GPT and Attention

![Trivial Cover Inside the Trivial Lab](Illustrations/CoverLowMath.png)

---

## Introduction: Mathematics We Can See

Imagine looking at a magnet.

You place iron filings around it, and suddenly a hidden structure becomes visible. The filings arrange themselves into curves. They follow directions. They form a pattern around something that cannot itself be seen.

You do not need to know electromagnetism to recognize that the pattern has structure.

Now imagine that a mathematical theorem describes the relationships behind that structure. The theorem is not the magnet, and the filings are not the theorem. Nevertheless, the physical object gives us an intuitive way to approach the mathematics.

This is one of the most useful ways to understand artificial intelligence.

We can approach mathematics through two complementary kinds of intuition:

- **Visual-geometric intuition:** points, directions, shapes, surfaces, distances, transformations and fields.
- **Band-structural intuition:** rhythm, repetition, frequency, harmonics, interference, combinations and patterns.

A geometric shape can show us how something is arranged in space. A musical pattern can show us how different components relate, repeat and combine.

Both can describe the same underlying relationships.

AI becomes easier to understand when we stop imagining it as a mysterious box of calculations and begin seeing it as a collection of structured transformations.

A neural network is built from connected operations. Each operation receives something, transforms it, and passes the result onwards. During learning, the system adjusts those transformations according to the difference between what it produced and what it should have produced.

That is already a useful mental model.

We will gradually develop it, beginning with familiar mathematical objects and ending with modern AI architectures.

The goal is not to replace mathematics with pictures. The goal is to make the pictures good enough that the mathematics has somewhere familiar to attach.

---

# 1. Numbers, Points and Directions

## 1.1 A number is one measurement

Imagine a thermometer.

It shows 22 degrees. That is one quantity, describing one property of the environment.

In mathematics, we can call this a **scalar**.

A scalar is simply one value. It might describe:

- Temperature.
- Weight.
- Brightness.
- Distance.
- Probability.
- The strength of a connection in an AI model.

A scalar does not need a direction. It tells us how much.

We can represent it with a letter:

`x = 22`

The letter is simply a name for the value.

## 1.2 A vector is an arrow

Now imagine walking through a city.

Knowing that you walked 500 metres is not enough to describe where you went. We also need a direction.

A vector combines magnitude and direction.

For example:

- 500 metres north.
- 200 metres east.
- 3 metres upwards.

We can represent a direction in a two-dimensional space using two numbers:

`v = [3, 2]`

This describes an arrow that moves three units horizontally and two units vertically.

<figure>
  <img
    src="https://upload.wikimedia.org/wikipedia/commons/8/87/Vector_components.svg"
    alt="A vector shown as an arrow on a coordinate grid"
  />
  <figcaption>
    A vector can be understood as a directed movement through a coordinate space.
  </figcaption>
</figure>

A vector is not necessarily a physical arrow. It can represent a position, a movement, a collection of measurements, or a description of something.

For AI, this is particularly important.

A computer can represent an image, a word, or a sound as a collection of numbers. Those numbers can be arranged into vectors.

The vector becomes a numerical description of the object.

## 1.3 Dimensions are directions of description

A flat map has two dimensions:

- Left and right.
- Forward and backward.

A room has three:

- Left and right.
- Forward and backward.
- Up and down.

A mathematical space can have many more dimensions.

In AI, a vector may contain hundreds or thousands of values. We cannot easily draw all those directions, but the idea remains the same.

Each dimension is another coordinate used to describe something.

For example, an AI system might represent a word through many numerical properties. These properties are not necessarily simple human categories such as colour or size. They are learned relationships that help the system distinguish and connect words.

**The important idea:** a vector is a point or direction described through several coordinated measurements.

---

# 2. Matrices: Transforming One Space into Another

Imagine a machine with several input channels and several output channels.

You put something into the machine, and it produces a transformed result.

A matrix is a mathematical structure that performs this kind of operation.

For a simple example, imagine a machine that receives two measurements:

- Input 1.
- Input 2.

It produces three new measurements:

- Output 1.
- Output 2.
- Output 3.

Each output depends on the inputs, but not necessarily in the same proportions.

The matrix stores those relationships.

| | Input 1 | Input 2 |
|---|---:|---:|
| Output 1 | 2 | 1 |
| Output 2 | 0 | 3 |
| Output 3 | 1 | 2 |

This is a small example of a matrix.

Each row describes how one output is constructed. Each column describes how one input contributes to the outputs.

The matrix is therefore not merely a rectangular table. It represents a system of relationships.

## 2.1 A matrix as a geometric machine

A matrix can also transform a geometric shape.

Imagine drawing a square on a sheet of transparent plastic.

You can:

- Rotate it.
- Stretch it.
- Compress it.
- Reflect it.
- Shear it into a slanted shape.

A matrix can describe many such transformations.

![Geometric transformation of a square on a coordinate grid](https://upload.wikimedia.org/wikipedia/commons/e/eb/Matrix_multiplication_diagram_2.svg)

This gives us a useful interpretation:

**A vector describes an object or position; a matrix describes how that description is transformed.**

In a neural network, matrices are used to transform groups of input values into groups of output values.

The values inside the matrix are often called **weights**.

They determine how strongly different input components influence each output.

## 2.2 Why rectangular matrices matter

An input does not always have the same number of components as an output.

A system might receive 100 measurements and produce 20 new measurements.

Another might receive 20 and produce 200.

This is why matrices are often rectangular rather than square.

The input and output spaces have different sizes.

A neural network can therefore change the number of features it works with as information moves through its layers.

---

# 3. Tensors: Collections of Collections

We have already seen three useful structures:

- A scalar is one value.
- A vector is a collection of values.
- A matrix is a rectangular collection of values.

A tensor generalizes this idea.

Think about a photograph.

A black-and-white photograph can be represented as a grid of brightness measurements.

A colour photograph contains additional information. Each pixel may have red, green and blue components.

We can imagine it as a stack of three image layers:

1. A red layer.
2. A green layer.
3. A blue layer.

Together, these layers describe the image.

This is a simple example of a tensor.

A tensor is a structured collection of numerical values that can have several dimensions.

| Object | Everyday picture | Mathematical structure |
|---|---|---|
| Scalar | One thermometer reading | One value |
| Vector | An arrow | One ordered list |
| Matrix | A spreadsheet | Rows and columns |
| Tensor | A stack of grids | Several dimensions of values |

The word *dimension* here describes the arrangement of the data, not necessarily a physical direction.

A tensor can represent an image, a sound, a batch of images, or the internal data of a neural network.

## 3.1 Tensor fields: values across a space

Now return to the magnet.

The filings reveal a pattern around the magnet. At different positions, the magnetic field has different directions and strengths.

This is the intuition behind a **field**.

A field assigns some value or relationship to positions in a space.

Examples include:

- Temperature across a room.
- Wind direction across a weather map.
- Magnetic field around a magnet.
- Pressure throughout a fluid.
- A force acting at different locations.

Some fields have one value at each position. Others have a direction or several components.

A tensor field is a generalization in which structured numerical values are associated with positions.

This idea is important in physics, geometry and machine learning.

In AI, tensor fields can be useful ways to describe spatially arranged information, although ordinary neural networks do not necessarily represent every layer as a physical field.

**The useful picture:** a tensor describes structured data; a tensor field describes how structured data varies across a space.

---

# 4. Movement, Velocity and Acceleration

Before understanding learning, we should understand change.

Imagine a car moving along a road.

Its position tells us where it is.

Its velocity tells us how quickly and in which direction its position changes.

Its acceleration tells us how its velocity changes.

These are three different descriptions of the same movement.

```mermaid
flowchart TD
    A["Position: Where am I?"] --> B["Velocity: How am I moving?"]
    B --> C["Acceleration: How is my movement changing?"]
    C --> B
    classDef first fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef second fill:#e7f4df,stroke:#558b45,color:#263d20
    classDef third fill:#fff0d9,stroke:#b47a2c,color:#573b15
    class A first
    class B second
    class C third
```

We can describe them simply:

- Position is a location.
- Velocity is a change of position.
- Acceleration is a change of velocity.

A car moving at a constant speed has velocity but no acceleration in the direction of travel.

A car that speeds up, slows down or turns is accelerating.

## 4.1 Why this matters for AI

AI systems also work with changing values.

A neural network receives an input, transforms it, and produces an output.

During training, its internal values are adjusted. These adjustments change the system's future responses.

We can use movement as an analogy:

- The current model is like a position.
- Its adjustment is like a movement.
- A changing adjustment can be compared to acceleration.

But we must distinguish the analogy from the actual implementation.

A neural network does not automatically have physical velocity or acceleration just because its values change. Those concepts become literal mathematical quantities only when we define a suitable process and measure its changes.

Still, the analogy helps us understand why learning is not merely storing a static table of answers.

Learning changes the system.

---

# 5. Linear, Logarithmic and Exponential Spaces

The same object can be measured in different ways.

Imagine a staircase.

If every step has the same height, the distance between steps is linear.

Now imagine that each step doubles the height of the previous one.

The staircase grows exponentially.

These are different ways of organizing change.

## 5.1 Linear space

In a linear scale, equal additions produce equal differences.

For example:

`1, 2, 3, 4, 5, 6`

Each step adds one.

This is natural for measuring distance along a road or counting objects.

## 5.2 Exponential space

In an exponential scale, equal steps multiply the previous value.

For example:

`1, 2, 4, 8, 16, 32`

Each step doubles.

This is useful for describing:

- Population growth.
- Repeated doubling.
- Computer memory sizes.
- Compound growth.
- Some physical and biological processes.

## 5.3 Logarithmic space

A logarithmic scale reverses this relationship.

Instead of asking how large a number is, we ask how many repeated multiplications would produce it.

For example, in base two:

| Linear value | Position in the doubling sequence |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 4 | 2 |
| 8 | 3 |
| 16 | 4 |
| 32 | 5 |

The logarithmic position turns multiplication into addition.

Doubling becomes one step upwards. Halving becomes one step downwards.

This is why logarithms are useful for understanding scale.

## 5.4 Why different spaces matter

Consider sound.

Human hearing can perceive a very wide range of frequencies. Musical pitch is often understood through ratios rather than equal numerical differences.

The difference between 100 and 200 Hz is an octave. The difference between 200 and 400 Hz is also an octave.

The numerical difference changes, but the proportional relationship remains the same.

This is a natural example of logarithmic organization.

A similar idea appears in many areas of science and engineering.

Some quantities are easier to understand through their absolute differences. Others are easier to understand through their ratios.

The choice of scale changes how we see the structure.

## 5.5 Square-root and squared spaces

Squaring a number emphasizes larger values.

For example:

- 2 becomes 4.
- 3 becomes 9.
- 4 becomes 16.

Taking the square root moves in the opposite direction.

This can be useful when changing how we represent distances, areas, energies or magnitudes.

Imagine a square.

Its side is a length. Its area grows with the square of that length.

If we know the area, the square root gives us the side length.

This is a simple geometric relationship between linear and squared descriptions.

In mathematical and computational models, changing coordinates can make certain relationships easier to express.

However, a square-root transformation does not automatically make every nonlinear problem linear. It depends on the function, the domain and the properties we want to preserve.

---

# 6. Neural Networks: A Chain of Transformations

Now we can assemble the pieces.

Imagine a factory with several machines.

The first machine receives raw material and makes an initial transformation.

The second machine receives that result and transforms it again.

The third machine continues the process.

A neural network works in a comparable way.

It receives numerical input, passes that input through layers of transformations, and eventually produces an output.

```mermaid
flowchart LR
    A["Input"] --> B["Layer 1"]
    B --> C["Layer 2"]
    C --> D["Layer 3"]
    D --> E["Output"]
    classDef input fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef layer fill:#e7f4df,stroke:#558b45,color:#263d20
    classDef output fill:#fff0d9,stroke:#b47a2c,color:#573b15
    class A input
    class B,C,D layer
    class E output
```

Each layer receives one collection of values and produces another.

A layer usually contains:

- Weights.
- Biases.
- A transformation rule.
- Often an activation function.

The weights determine how inputs contribute to outputs.

The bias shifts the result.

The activation function changes how the result responds.

## 6.1 What does a weight mean?

Imagine several microphones recording a room.

One microphone is close to a speaker. Another is far away.

If we combine their measurements, we might give one microphone more influence than the other.

A weight does something similar.

It controls the contribution of one value to another calculation.

A positive weight can strengthen a contribution.

A negative weight can oppose it.

A small weight can make a contribution weak.

A large weight can make it strong.

During learning, the network adjusts these weights.

## 6.2 What does a bias mean?

Imagine a weighing scale that starts at 5 kilograms instead of zero.

Every measurement is shifted.

A bias is an additional value that shifts a calculation.

It gives the system more flexibility than weights alone.

## 6.3 What does an activation function do?

Imagine a water valve.

Below a certain pressure, it remains closed. Above that pressure, it opens.

This is a simple example of a nonlinear response.

An activation function gives a neural network a comparable ability to change its response depending on the input.

One common activation function is ReLU:

- Negative values become zero.
- Positive values pass through.

Another common function is sigmoid, which compresses values into a range between zero and one.

The important point is that activation functions introduce nonlinear behavior.

Without nonlinear activation, a chain of ordinary linear transformations can be combined into one larger linear transformation.

That would severely limit what the network could represent.

Activation functions allow networks to describe more complicated relationships.

They do not literally create time, but they make the transformation of information more expressive.

---

# 7. Learning: Comparing Results and Correcting Mistakes

Imagine learning to throw a ball into a basket.

You throw it.

It lands too far to the left.

You adjust your direction.

You throw again.

This process involves:

1. Producing an attempt.
2. Comparing the result with the target.
3. Identifying the direction of the mistake.
4. Adjusting the next attempt.

A neural network learns through a related process.

It produces an output and compares that output with the expected result.

The difference is measured using a **loss function**.

A loss function gives the system a numerical indication of how wrong its prediction is.

For example:

- Predicting the correct answer gives a low loss.
- Predicting a very different answer gives a higher loss.

The system then adjusts its internal weights to reduce the loss.

## 7.1 The gradient: which way should we move?

Imagine standing on a hill in fog.

You want to reach the lowest point.

You can feel the slope beneath your feet. That tells you which direction goes uphill or downhill.

A gradient is a mathematical description of how a quantity changes in different directions.

For AI training, the gradient tells us how changing a parameter affects the loss.

It provides a direction for correction.

The basic idea is:

- Calculate the error.
- Find how the error depends on the weights.
- Adjust the weights in a direction that reduces the error.

This is the foundation of gradient descent.

## 7.2 Backpropagation: sending the correction backwards

A neural network calculates its output in the forward direction.

The input travels through the layers until the system produces an answer.

But when the answer is wrong, we need to determine which earlier parts contributed to the error.

This is where backpropagation comes in.

Imagine a production line.

The final product is defective. We inspect the result and trace the problem back through the machines that produced it.

Backpropagation does something mathematically similar.

It calculates how much each earlier value and weight contributed to the final error.

The information travels backwards through the network.

```mermaid
flowchart TD
    A["Input"] --> B["First transformation"]
    B --> C["Second transformation"]
    C --> D["Prediction"]
    D --> E["Compare with target"]
    E --> F["Calculate error"]
    F --> G["Send correction information backwards"]
    G --> C
    C --> B
    B --> H["Adjust weights"]
    classDef forward fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef correction fill:#fff0d9,stroke:#b47a2c,color:#573b15
    class A,B,C,D forward
    class E,F,G,H correction
```

Backpropagation is not the network thinking backwards in the human sense.

It is a mathematical method for calculating how the error depends on the internal parameters.

Nevertheless, the analogy of tracing tension backwards through a structure is useful.

## 7.3 Learning as reducing tension

Imagine a stretched net.

Some parts are pulled too strongly. Other parts are loose.

If you adjust the connections, the tension changes throughout the net.

A neural network also contains many interconnected values. Changing one weight can affect several later calculations.

During training, the system repeatedly adjusts its connections to reduce the measured error.

This gives us a useful intuitive picture:

**Learning is the gradual reorganization of a connected structure so that its outputs better satisfy a target.**

It is not a literal physical tension field, but the analogy helps us understand the connected nature of the correction process.

---

# 8. Backgradient and the Tensor Field Picture

We can now return to the idea of a field.

Imagine a flexible material.

You press one point, and the material changes shape. The surrounding points are affected as well.

The final shape depends on many connected relationships.

A neural network has a similar structural property.

Each layer transforms values, but those values are connected through the weights and operations of the entire network.

When an error appears at the output, backpropagation calculates how that error relates to earlier parts of the system.

The correction is therefore not isolated to one number.

It propagates through a network of relationships.

We can imagine this as a field of influence.

## 8.1 Local corrections and global consequences

Suppose a network has many layers.

A small change in an early layer may influence many later outputs.

Likewise, an error at the final output may depend on many earlier transformations.

The system must account for these dependencies.

This is why the mathematics uses derivatives, gradients and Jacobians.

A Jacobian is a table describing how changes in several input values affect several output values.

In simple terms, it is a map of influence.

It tells us how one part of a system responds when another part changes.

## 8.2 The backgradient analogy

We can use the word **backgradient** as an intuitive description of correction information travelling backwards through a connected structure.

The established engineering term is *backpropagated gradient*.

The distinction matters:

- The gradient describes how the error changes with parameters.
- Backpropagation calculates those relationships through the network.
- The optimizer uses the result to adjust the parameters.

The tensor perspective helps us see why this is not just one correction travelling through a line.

It is a coordinated correction across many connected dimensions.

## 8.3 Why training can be difficult

Imagine a long chain of connected machines.

If every machine weakens a signal, the influence from the beginning may become extremely small by the time it reaches the end.

If every machine amplifies it, the influence may become enormous.

Neural networks can suffer from similar problems:

- Vanishing gradients.
- Exploding gradients.

These problems can make learning slow or unstable.

Modern architectures use techniques such as normalization, residual connections and carefully chosen activation functions to help control this behavior.

---

# 9. Convolutional Neural Networks: Learning Through Local Patterns

Imagine looking at a photograph.

You do not need to understand the entire photograph at once to recognize a face.

You can begin with smaller patterns:

- Lines.
- Corners.
- Curves.
- Edges.
- Textures.

These patterns combine into larger structures.

A convolutional neural network, or CNN, uses this kind of local pattern processing.

## 9.1 A small window moving across an image

Imagine placing a small transparent window over a photograph.

You inspect the part inside the window.

Then you move the window a little and inspect the next part.

A CNN uses filters that operate on local regions of an image.

A filter might respond strongly to:

- A horizontal edge.
- A vertical edge.
- A diagonal line.
- A small texture.
- A more complex visual pattern.

The same filter is applied at many positions.

This is called **convolution**.

<figure>
  <img src="https://upload.wikimedia.org/wikipedia/commons/1/19/2D_Convolution_Animation.gif" alt="A small filter moving across a grid during convolution" />
  <figcaption>A filter examines local regions and produces a new feature map.</figcaption>
</figure>

## 9.2 Feature maps

The result of applying a filter is another grid.

This grid is called a feature map.

It shows where the filter detected its preferred pattern.

One feature map might respond to horizontal edges.

Another might respond to curves.

Another might respond to more complicated structures learned during training.

As layers are combined, the network can build increasingly complex representations.

```mermaid
flowchart LR
    A["Image"] --> B["Local edges"]
    B --> C["Textures and shapes"]
    C --> D["Parts of objects"]
    D --> E["Object representation"]
    E --> F["Classification"]
    classDef visual fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef meaning fill:#e7f4df,stroke:#558b45,color:#263d20
    class A,B,C,D visual
    class E,F meaning
```

This is a simplified illustration. Real CNNs can use many parallel filters and more complicated arrangements.

## 9.3 Why local patterns are useful

Imagine recognizing a bicycle.

You can recognize parts of it:

- Wheels.
- Frame.
- Handlebars.
- Pedals.

The arrangement of these parts helps you recognize the whole object.

CNNs use learned visual features in a comparable way.

They are especially useful for images because nearby pixels often contain related information.

A local filter can recognize a pattern regardless of where it appears in the image.

This gives ordinary convolution an important property called **translation equivariance**: moving a pattern in the input generally moves its response in the feature map.

This is not the same as complete position independence or scale invariance.

A CNN does not automatically recognize an object at every possible size or orientation. Those abilities depend on its architecture, training data and additional techniques.

---

# 10. Sound, Frequency and Neural Networks

The same structural ideas can be used with sound.

Imagine hearing a musical note.

A note can be described by its frequency, but real sounds often contain several frequencies at once.

A musical instrument produces a fundamental tone and additional harmonics.

The combination gives the instrument its characteristic sound.

A sound recording can be represented as a waveform, or transformed into a frequency-based representation.

This gives AI another way to recognize patterns.

For example, a sound recognition system might identify:

- Speech.
- Music.
- Footsteps.
- Birds.
- Mechanical noise.

## 10.1 The geometric and auditory views

A waveform is a visual curve.

A frequency spectrum shows which frequencies are present.

A spectrogram shows how those frequencies change over time.

These are different representations of the same sound.

<figure>
  <img
    src="https://upload.wikimedia.org/wikipedia/commons/6/61/FFT-Time-Frequency-View.png"
    alt="A signal represented in both time and frequency domains"
  />
  <figcaption>
    Time-based and frequency-based representations reveal different aspects of a signal.
  </figcaption>
</figure>

This is a good example of why different mathematical spaces matter.

Sometimes the original representation makes a pattern difficult to see.

A transformed representation makes the same pattern easier to recognize.

AI often works by learning useful representations of data.

---

# 11. Recurrent Networks: Processing Sequences

Imagine reading a sentence.

The meaning of the final word often depends on what came before it.

If someone says:

"The dog chased the..."

You expect the next word to relate to the previous words.

A recurrent neural network, or RNN, processes information as a sequence.

It maintains an internal state that carries information from earlier steps.

```mermaid
flowchart LR
    A["Input 1"] --> B["State 1"]
    B --> C["State 2"]
    D["Input 2"] --> C
    C --> E["State 3"]
    F["Input 3"] --> E
    E --> G["Output"]
    classDef data fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef state fill:#e7f4df,stroke:#558b45,color:#263d20
    class A,D,F data
    class B,C,E,G state
```

The state is like a working memory.

It helps the network use previous information when processing the next input.

RNNs were important in speech recognition, language processing and sequence prediction.

However, ordinary recurrent networks can struggle to preserve information across long sequences.

Architectures such as LSTM and GRU were developed to improve this.

Modern large language models usually use Transformer architectures instead.

---

# 12. GPT: Predicting Language Through Relationships

GPT stands for **Generative Pre-trained Transformer**.

It is a language model that learns patterns in text and generates new text.

Imagine reading a very large library.

Over time, you become familiar with:

- How words are used.
- How sentences are formed.
- Which ideas often appear together.
- How questions and answers are structured.
- How explanations, stories and arguments develop.

A language model learns statistical relationships from large amounts of text.

It does not simply store every sentence as a fixed answer.

Instead, it learns numerical representations and transformations that help it predict what comes next.

## 12.1 Tokens: pieces of language

A language model does not necessarily process whole words as single objects.

Text is divided into smaller units called **tokens**.

A token might be:

- A complete word.
- Part of a word.
- A punctuation mark.
- A space-related unit.

The model converts tokens into numerical representations.

These representations are called embeddings.

An embedding is a vector describing a token in a learned numerical space.

Words and tokens that appear in related contexts can develop related representations.

This does not mean that every coordinate has a simple human-readable meaning.

The model learns useful relationships across many dimensions.

## 12.2 From tokens to generated text

A simplified GPT process looks like this:

```mermaid
flowchart TD
    A["Text input"] --> B["Tokenization"]
    B --> C["Numerical embeddings"]
    C --> D["Transformer layers"]
    D --> E["Next-token probabilities"]
    E --> F["Select a token"]
    F --> G["Add token to context"]
    G --> D
    G --> H["Generated text"]
    classDef input fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef process fill:#e7f4df,stroke:#558b45,color:#263d20
    classDef output fill:#fff0d9,stroke:#b47a2c,color:#573b15
    class A,B,C input
    class D,E,F,G process
    class H output
```

The model repeatedly predicts a next token.

The selected token becomes part of the context for the next prediction.

This is called **autoregressive generation**.

It is how GPT can produce a paragraph one token after another.

## 12.3 Training and inference

There are two important stages.

**Training** is when the model learns its internal parameters from data.

It repeatedly makes predictions, measures errors and adjusts its weights.

**Inference** is when the trained model is used to produce answers.

During inference, the model generally uses its learned parameters to process the supplied context and generate output.

The distinction is important.

Training changes the model's learned parameters. Ordinary inference does not normally retrain the entire model after every answer.

---

# 13. Attention: Looking at Relationships Between Words

Now we reach one of the most important ideas in modern language models.

Imagine reading this sentence:

"The animal crossed the road because it was frightened."

What does "it" refer to?

You need to connect the pronoun with something earlier in the sentence.

Now consider:

"The animal crossed the road because the traffic was approaching."

The relationships are different.

A language model needs a way to determine which parts of the context are important when processing a particular token.

This is the purpose of **attention**.

## 13.1 Attention as comparison

Imagine a group of people sitting around a table.

Each person has something to contribute.

When one person speaks, the others decide how relevant that contribution is to the current discussion.

Attention works in a mathematical way.

For each token, the model creates three representations:

- **Query:** what this token is looking for.
- **Key:** what another token offers for comparison.
- **Value:** the information that can be taken from that token.

The query is compared with keys.

The comparisons produce relevance scores.

Those scores are converted into weights.

The values are then combined according to those weights.

This creates a new representation that includes information from relevant parts of the context.

## 13.2 A visual example

Imagine a sentence:

"The cat sat on the mat because it was tired."

When processing "it", the model can compare that token with earlier tokens.

The relationship with "cat" may be useful.

The relationship with "mat" may be less useful.

Attention provides a mechanism for calculating these relationships.

It does not require the model to follow a fixed grammar rule for every sentence. The relationships are learned through training.

## 13.3 Attention as a weighted mixture

We can describe the basic idea without advanced mathematics:

1. Each token produces a query, key and value.
2. The query is compared with the keys.
3. The comparisons produce scores.
4. The scores become weights.
5. The values are combined using those weights.

A familiar analogy is a mixing desk.

Each sound channel has its own volume.

The final sound is a mixture of the channels, with some louder than others.

Attention similarly combines information, giving different parts different influence.

## 13.4 Why there are three representations

The query, key and value have different roles.

| Representation | Everyday analogy | Function |
|---|---|---|
| Query | A question | What information is relevant now? |
| Key | A label | How can this information be matched? |
| Value | The content | What information should be passed onwards? |

They are all learned numerical transformations.

They are not literal questions, labels or objects. The analogy describes their roles.

## 13.5 Attention maps

We can visualize attention as a table.

Each row represents a token looking at other tokens.

Each column represents a token that can contribute information.

A stronger value means that the corresponding relationship receives more weight in that attention operation.

```mermaid
flowchart TD
    A["Current token"] --> B["Query"]
    C["Context tokens"] --> D["Keys"]
    C --> E["Values"]
    B --> F["Compare query with keys"]
    D --> F
    F --> G["Relevance weights"]
    G --> H["Combine values"]
    E --> H
    H --> I["Updated token representation"]
    classDef query fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef value fill:#e7f4df,stroke:#558b45,color:#263d20
    classDef result fill:#fff0d9,stroke:#b47a2c,color:#573b15
    class A,B,C,D query
    class E,F,G value
    class H,I result
```

Attention is one of the central mechanisms that allows Transformers to process relationships across a context.

## 13.6 Multiple attention heads

Imagine listening to a conversation while paying attention to several things:

- Who is speaking?
- What is being discussed?
- Which words refer to earlier ideas?
- What is the emotional tone?
- Which parts are connected?

A Transformer can use multiple attention heads.

Each head performs its own attention operation.

The heads can learn different patterns of relationships.

Their results are combined into a larger representation.

We should not assume that every head has one simple human interpretation. Their learned functions can be complicated and overlapping.

## 13.7 Causal attention

GPT generates text from left to right.

When predicting the next token, it should not use future tokens that have not yet been generated.

Causal masking enforces this restriction.

Imagine reading a book with a cover over the pages that come after the one you are reading.

You can use the previous pages, but not the hidden future.

This is how causal attention preserves the direction of generation.

---

# 14. Transformers: Combining the Pieces

A Transformer is more than attention.

A typical Transformer block includes:

- An attention operation.
- A transformation that processes each position.
- Residual connections.
- Normalization.

These components work together.

The attention operation combines information from different positions.

The other transformations further process the resulting representations.

Residual connections allow information to pass through a block along an additional path. This helps deeper networks remain trainable.

Normalization helps control the scale and distribution of internal values.

A simplified Transformer block looks like this:

```mermaid
flowchart TD
    A["Input representations"] --> B["Attention"]
    B --> C["Combine with residual path"]
    C --> D["Normalization"]
    D --> E["Feed-forward transformation"]
    E --> F["Combine with residual path"]
    F --> G["Normalization"]
    G --> H["Output representations"]
    classDef input fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef operation fill:#e7f4df,stroke:#558b45,color:#263d20
    classDef output fill:#fff0d9,stroke:#b47a2c,color:#573b15
    class A input
    class B,C,D,E,F,G operation
    class H output
```

A large language model stacks many such blocks.

Each block transforms the representations further.

The resulting model can learn complicated relationships between words, sentences and larger pieces of context.

---

# 15. Other AI Architectures

CNNs and Transformers are important, but they are not the whole field.

Different architectures are useful for different kinds of problems.

## 15.1 Autoencoders: Compressing and Reconstructing

Imagine packing a large object into a smaller container.

The container cannot preserve every detail in the same form, so the system must learn which information is important.

An autoencoder compresses input into a smaller representation and then attempts to reconstruct the original.

```mermaid
flowchart LR
    A["Input"] --> B["Encoder"]
    B --> C["Compressed representation"]
    C --> D["Decoder"]
    D --> E["Reconstructed output"]
    classDef original fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef middle fill:#e7f4df,stroke:#558b45,color:#263d20
    classDef result fill:#fff0d9,stroke:#b47a2c,color:#573b15
    class A original
    class B,C,D middle
    class E result
```

This can help a system learn compact representations of data.

## 15.2 Variational Autoencoders: Learning a Space of Possibilities

A variational autoencoder, or VAE, extends the autoencoder idea.

Instead of encoding an input as one fixed point, it learns a distribution in a latent space.

This allows the system to sample new points and generate variations.

Imagine a map of possible faces.

Instead of storing one face as one fixed object, the model learns a space in which different features can vary.

The result is a system that can generate new examples from learned distributions.

## 15.3 Generative Adversarial Networks: Two Systems in Competition

A GAN contains two networks:

- A generator creates examples.
- A discriminator tries to distinguish generated examples from real ones.

Imagine an artist and an inspector.

The artist creates a picture. The inspector evaluates whether it looks genuine.

Both improve through competition.

This is the basic intuition behind a Generative Adversarial Network.

## 15.4 Diffusion Models: Building Structure from Noise

Imagine starting with a photograph and gradually adding random noise until the image becomes unrecognizable.

A diffusion model learns a process that can reverse this corruption.

During generation, it starts with noise and gradually produces a structured result.

```mermaid
flowchart LR
    A["Random noise"] --> B["Early structure"]
    B --> C["Recognizable forms"]
    C --> D["Details"]
    D --> E["Generated image"]
    classDef noise fill:#e8e8e8,stroke:#777,color:#333
    classDef middle fill:#dceeff,stroke:#3675a9,color:#17334d
    classDef result fill:#e7f4df,stroke:#558b45,color:#263d20
    class A noise
    class B,C,D middle
    class E result
```

Diffusion models are widely used in image generation and other generative tasks.

## 15.5 Graph Neural Networks: Learning Relationships Between Objects

Imagine a social network.

People are represented as points, and their relationships are represented as connections.

A graph neural network processes information through these connections.

This is useful when the relationships between objects are as important as the objects themselves.

Examples include:

- Molecular structures.
- Social networks.
- Road networks.
- Knowledge graphs.
- Connected physical systems.

A graph is not necessarily a grid or a sequence. It can have a more flexible structure.

## 15.6 Reinforcement Learning: Learning Through Consequences

Imagine learning to play a game.

You take an action.

The game responds.

You receive a reward or a penalty.

Over many attempts, you learn which actions lead to better results.

This is the basic idea of reinforcement learning.

An agent interacts with an environment and learns to choose actions that improve its long-term reward.

It is different from ordinary supervised learning, where the model is trained using examples with expected answers.

---

# 16. A Unified Picture: Different Views of the Same Structure

We have now seen many kinds of AI.

They may appear very different, but they share some general principles.

| AI structure | Intuitive picture | What it does |
|---|---|---|
| Neural network | Connected machines | Transforms numerical representations |
| CNN | Moving pattern detector | Finds local features |
| RNN | Working memory | Processes sequences |
| Transformer | Relationship comparison system | Combines information across context |
| Autoencoder | Compression and reconstruction | Learns compact representations |
| VAE | Map of possibilities | Learns a generative latent space |
| GAN | Creator and inspector | Learns through competition |
| Diffusion model | Structure emerging from noise | Generates data through a learned reverse process |
| Graph network | Connected objects | Learns from relationships |
| Reinforcement learning | Trial and consequence | Learns actions through rewards |

The architectures differ, but many of them involve:

- Representing information numerically.
- Transforming that information.
- Combining relationships.
- Comparing results with objectives.
- Adjusting parameters.
- Producing new outputs.

This is the broad mathematical territory of AI.

---

# 17. A Laegna-Inspired Interpretation of Space and Structure

The previous sections describe established mathematical and engineering concepts.

Now we can consider a different question:

**Can changing the way we organize space make the relationships easier to understand?**

This is where the Laegna perspective becomes interesting.

Laegna explores different relationships between linear, logarithmic and exponential representations, as well as different orders of structure.

These ideas can provide alternative ways to think about mathematical transformations.

They should not be confused with standard neural-network terminology. They are an additional interpretive framework.

## 17.1 Linear and logarithmic views

Consider a sequence that doubles:

`1, 2, 4, 8, 16, 32`

In ordinary linear measurement, the distances between the values increase.

In logarithmic measurement, the steps are equal.

This means that the same sequence has two different geometrical appearances.

One view emphasizes the actual magnitude.

The other emphasizes the proportional relationship.

Laegna's octave interpretation gives particular importance to these repeated proportional steps.

An octave is a useful intuitive bridge because it appears in both musical pitch and exponential scaling.

## 17.2 Internal and external descriptions

Imagine looking at a building.

From outside, you see its overall shape.

From inside, you see rooms, corridors and internal connections.

Both descriptions concern the same building, but they organize information differently.

This is a useful analogy for internal and external representations.

A mathematical system can be described through:

- Its external input and output.
- Its internal transformations.
- Its relationships between components.
- Its behavior across different scales.

Laegna explores these relationships through its own vocabulary of internal and external spaces.

For AI, this suggests useful questions:

- What does the system receive?
- What does it produce?
- What happens inside?
- Which structures are preserved?
- Which structures change?
- How does a change in representation affect the whole system?

These questions are useful even when we do not adopt any particular Laegna interpretation.

## 17.3 Scalar and vector as different levels of description

A scalar is one value.

A vector is an ordered collection of values.

In Laegna's exploration, these structures can be considered through different orders and relationships, including the placement and interpretation of zero.

The important distinction is that conventional mathematics already has precise meanings for scalar and vector operations.

Laegna's dual-zero interpretation is an additional conceptual framework, not a replacement for the ordinary algebraic definitions.

This separation allows us to explore new structures without confusing them with established vector arithmetic.

## 17.4 Matrices as relationships between two sides

A matrix has an input side and an output side.

For a neural-network layer, the number of input components determines the number of columns, while the number of output components determines the number of rows.

This gives us a natural two-sided structure:

- What enters.
- What is stored in the transformation.
- What emerges.

A matrix can therefore be seen as a bridge between two spaces.

The input and output need not have the same dimensions.

This is a particularly useful connection to Laegna's interest in paired structures and internal/external relationships.

## 17.5 Space squared and square-root space

Laegna uses expressions such as:

- `Space'' = Space^2`
- `Space'' = sqrt(Space)`

These can be read as proposals for alternative ways of organizing a space.

The square expands a linear quantity into a squared quantity.

The square root moves from a squared quantity back towards a linear one.

The geometric example is straightforward:

- A side length determines a square's area.
- The area determines the side length through a square root.

However, a transformed coordinate system is not automatically a new physical dimension, nor does squaring a space automatically make every operation linear.

To use such transformations rigorously, we need to specify what the points represent, how distances are measured, and which operations must remain consistent.

That is where further mathematical investigation begins.

---

# 18. Functional Iteration: A Function Acting Again on Its Own Result

Consider a simple machine.

You put a number into it, and it doubles the number.

If you put 3 into the machine, you get 6.

If you put 6 into it again, you get 12.

You can repeat the operation.

This is called **functional iteration**.

The function acts on its own previous output.

In ordinary mathematics, we distinguish this from ordinary powers.

- `f(x)^2` means squaring the output of the function.
- `f(f(x))` means applying the function twice.

These are different operations.

For example, if the function doubles its input:

- Starting with 3, one application gives 6.
- A second application gives 12.
- Squaring the first result gives 36.

Functional iteration can be useful when studying repeated transformations.

## 18.1 Fractional iteration

Could a function act for half a step?

Imagine a machine that doubles a value.

A natural half-step would multiply the value by the square root of two.

Two such half-steps would produce one complete doubling.

This is a simple example of how a fractional iteration can be defined for a suitable function.

More complicated functions require more careful mathematical conditions.

A fractional step cannot simply be assumed to exist for every arbitrary function.

## 18.2 Changing the space

Sometimes a transformation looks complicated in one coordinate system but simpler in another.

Imagine a curved road viewed from above.

Its path may be complicated in ordinary coordinates.

If we use coordinates that follow the road, its movement may become easier to describe.

This is the intuition behind changing the mathematical representation of a system.

In more advanced mathematics, a transformation can sometimes be expressed in a coordinate system where repeated application becomes simpler.

This is related to functional conjugation and the study of fractional iterates.

It is a promising connection to explore when studying how transformations behave across different scales.

---

# 19. Why Linear Transformations Alone Are Not Enough

We have already seen that a matrix can transform a space.

But there is an important limitation.

If we combine several purely linear transformations, the result is still linear.

In other words, a long chain of linear matrix operations can be represented by one equivalent linear transformation.

This means that simply adding more linear layers does not give a network unlimited expressive power.

Nonlinear activation functions change this.

They allow the network to represent more complicated relationships.

Imagine drawing a straight line.

No matter how many times you stretch, rotate or move it through ordinary linear transformations, its underlying linear structure remains.

Now imagine bending the line.

You have introduced a different kind of structure.

This is the intuitive role of nonlinear activation.

The network can now combine linear transformations with nonlinear changes to represent more complex functions.

---

# 20. A Small Practical Example

We can express a very simple neural-network layer in Python.

```python
import numpy as np

# Two input measurements
x = np.array([2.0, 3.0])

# A transformation with two inputs and three outputs
W = np.array([
    [2.0, 1.0],
    [0.0, 3.0],
    [1.0, 2.0]
])

# Additional shift
b = np.array([0.5, 0.0, -1.0])

# Transform the input
z = W @ x + b

# Simple ReLU activation
y = np.maximum(0, z)

print("Input:", x)
print("Before activation:", z)
print("After activation:", y)
```

The important operations are:

- `x` is the input vector.
- `W` is the matrix of weights.
- `b` is the bias.
- `W @ x` transforms the input.
- The activation changes the response.
- `y` is the resulting output vector.

The example is small, but the structure is the same kind of structure used in much larger neural networks.

A real model can contain millions or billions of parameters and many layers.

The basic idea remains recognizable.

---

# 21. What to Study Next

This introduction is intended to give readers a conceptual map.

It does not replace the mathematical and engineering subjects behind AI. It helps readers recognize what those subjects are about before studying their technical details.

| If you understood... | The next subject to explore |
|---|---|
| Numbers and arrows | Scalars, vectors and vector spaces |
| Transforming shapes | Linear algebra and matrices |
| Collections of grids | Tensors and tensor operations |
| Movement and change | Calculus and differential equations |
| Linear and logarithmic scales | Exponential functions and logarithms |
| Fields around objects | Vector fields and tensor fields |
| Learning through correction | Optimization and gradient descent |
| Backwards error propagation | Chain rule and backpropagation |
| Local image patterns | Convolution and signal processing |
| Sound and frequency | Fourier analysis and spectrograms |
| Sequential information | Recurrent neural networks |
| Contextual relationships | Attention and Transformers |
| Compressed representations | Autoencoders and latent spaces |
| Generating new data | Generative models and diffusion |
| Connected objects | Graph theory and graph neural networks |
| Learning through consequences | Reinforcement learning |

The mathematical subjects are not isolated islands.

They connect.

Linear algebra describes transformations. Calculus describes change. Probability describes uncertainty. Optimization describes how to improve a result. Information theory describes the structure and limits of information.

Together, they provide much of the foundation for modern AI.

---

# Conclusion: Seeing the Structure Before the Formula

We began with a magnet.

Its invisible field became visible through the arrangement of iron filings.

Then we explored points, arrows, matrices, tensors, movement, transformations, learning and attention.

The same general principle appeared repeatedly:

- A point describes a position.
- An arrow describes a directed relationship.
- A matrix transforms a collection of values.
- A tensor organizes values across several dimensions.
- A field describes how something varies across a space.
- A neural network combines transformations.
- Learning adjusts those transformations.
- Attention compares relationships and combines relevant information.

The different AI architectures are different ways of organizing these operations.

Some are especially good at local visual patterns. Others process sequences, compare relationships, compress information or generate new examples.

Their mathematics can become extremely advanced, but their basic structures can often be understood through familiar objects and processes.

This does not mean that a magnet is a neural network, that a musical scale is a Transformer, or that biological learning and machine learning are identical.

It means that nature, mathematics and engineering often share recognizable patterns of organization.

We can use those patterns to develop intuition.

And once we have intuition, technical mathematics becomes easier to approach: we know what kind of structure we are trying to describe, what questions to ask, and which tools might help us answer them.

**The purpose of mathematical intuition is not to avoid precision. It is to recognize the structure that precision will eventually describe.**
