Welcome to the dl wiki! 

The backbone of any Tensorflow program is going to be a graph.

# Tesorflow Prgramming Model
Big idea: express a numeric computation as a # flow graph

- Graph nodes are **operations**  which have any number of inputs and a single outputs , each ops(functions) can be evaluated.

- Graph edges are **tensors** which flow between nodes

# Graphs

## 1. basic Graph 

### 1.1 define a  graph: one hidden layer that we are trying to define.

types of nodes:


- Variable/Parameters : W, b ( features: retain/save/make gradient updates by default/value of variable)

- placeholders: X ( feed the graph at the runtime )

- Math operation: Relu , Matmul, Add

last node: h refers to op!

<img width="776" alt="image" src="https://user-images.githubusercontent.com/6679193/179658156-f2c2fe39-7ca7-44d2-b0f6-51f2afce271d.png">

tensorflow codes: 
![image](https://user-images.githubusercontent.com/6679193/179658240-f9ad57d7-2ab4-486c-a7f3-f5da12a5273d.png)

### 1.2 run the graph

deploy the graph onto a **session**, a binding to a particular execution context (e.g CPU, GPU, google tensor processing unit)

Fetches && Feed

- Fetches : h in this case, list of graph nods that return the outputs of the nodes. 

- Feed: X in this case ,a dictionary  mapping  from graph nodes to actual values that we want to run in our model.

codes:
 
    sess = tf.Session() #default environment 
    sess.run(tf.initialize_all_variables()) # initial all the variables (W,X etc) ,lazy initialize
    sess.run(h, {x: np.random.random(100,784)}). # fetches: h , feed: {}

### 1.3 Traing the Graph

define the loss

build loss node using labels and **predition**

   predction = tf.nn.softmax(...) # Output of neural network, 问题：predtion和fetches有什么区别
   label = tf.placeholder(tf.float32, [100,10]) # number of classes: 10 #groundtruth 
   cross_entropy = -tf.reduce_sum(label* tf.log(predction), axis=1)

compute Gradients and train

    train_step = tf.train.GradientDescentOptimizer(0.5).minimize(cross_entroy) #compute the gradient,  adds optimization operation 

    session.run(train_step, feed_dict) # fetches: train_step ( predcition->loss->train_step(optimization ops))

![image](https://user-images.githubusercontent.com/6679193/179666087-0ed45be1-8e5d-4b2d-b95d-83fe17efec0a.png)







# References:

斯坦福Tensorflow课程
https://www.youtube.com/watch?v=PicxU81owCs
DL相关资料汇总
https://zhuanlan.zhihu.com/p/337548019 

