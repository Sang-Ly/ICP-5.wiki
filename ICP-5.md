### ICP 5 Node-Red

Sources Code
https://github.com/Sang-Ly/ICP-5/blob/master/ICP%205

Video
https://www.youtube.com/watch?v=KEB0WEVfTQ8&feature=youtu.be

### Introduction
Creating an in class project using Node Red. Within Node Red integrate posting a weather stat onto Twitter. Including Switch Node, Change Node, RBE Node, Range Node, HTTP input and output Node, File Node, using Web Socket Node and lastly using MQTT Node. Integrate all of them together. 

### Objectives
The objective of this in class project is to make all the component work together in a meaningful way. When the Twitter post is used, it must post on the selected Twitter account. The Switch Node will allow us to create a switch statement, which allow us to display different message for different input. The same thing with the Change Node, the RBE Node allow us to throw an exceptional error when occur. The range node allow us to create a range of integer value. HTTP input and output allow us to create a web page and display image, we can also use the File Node to get an image from our computer as well, text, etc. And lastly Web Socket and MQTT Nodes allow us to transmit data in and out.

### Approach/Method
The approach that I followed to complete this task was to create each component and using different value to test what the output will be. Our teacher provided us some test demo with the power point that allow us to have an idea how to create the Node. Afterward I created each Node component and test its functionality, I integrate all the component together to create one big usable program. I created a weather map and was able to post it onto my Twitter account for visual.  

### Workflow
I made sure that one component is fully working before I started to integrate another component to create a big program. I first started with getting the weather data and posting it to my Twitter account. Once I am able to display the weather on my Twitter, I began to integrate both of the Web Socket Node and MQTT for transmitting data and display the data with my output node. Next, I integrated the Switch Node and Range Node which allow me to display different messages for the input value I received from my random generator. After that, I integrated an error exception node to allow me if the value of the random generator is too high than what I wanted. And lastly, I create a web page using HTTP input and output node. In my web page I created a table that the user can click, which will redirect the user to another web page. The other web page which was displaying my file image. Which I used the file node to created that file image.

<a href="http://tinypic.com?ref=2eg5y06" target="_blank"><img src="http://i64.tinypic.com/2eg5y06.png" border="0" alt="Image and video hosting by TinyPic"></a>

<a href="http://tinypic.com?ref=16awknc" target="_blank"><img src="http://i64.tinypic.com/16awknc.png" border="0" alt="Image and video hosting by TinyPic"></a>

<a href="http://tinypic.com?ref=28lcadl" target="_blank"><img src="http://i65.tinypic.com/28lcadl.png" border="0" alt="Image and video hosting by TinyPic"></a>

### Circuit Diagram
<a href="http://tinypic.com?ref=2lt0ys7" target="_blank"><img src="http://i68.tinypic.com/2lt0ys7.png" border="0" alt="Image and video hosting by TinyPic"></a>

<a href="http://tinypic.com?ref=10hr51c" target="_blank"><img src="http://i67.tinypic.com/10hr51c.png" border="0" alt="Image and video hosting by TinyPic"></a>

<a href="http://tinypic.com?ref=2yw8l5g" target="_blank"><img src="http://i68.tinypic.com/2yw8l5g.png" border="0" alt="Image and video hosting by TinyPic"></a>
This is my Node Red Circuit diagram. This is how to connected all the component part together and integrate their function. From the Switch to the change message Node to the output Node. From getting the weather from open weather map to posting the data to Twitter and displaying it in Json and readable message for debug.
 
### Parameter
The parameter I had included for this in class project is Twitter Development Account. Without the Twitter Development Account I would not be able to access the Twitter API key and tokens for me to be able to post on Twitter. Along with the API key I also used several nodes, Switch Node, Change Node, RBE Node, Range Node, HTTP input and output Node, File Node, using Web Socket Node and lastly using MQTT Node.

### Evaluation/Discussion 
I find it best to work on each component separately before integrating them all together is easier because it allow me to learn what each component does. First I started with the open weather map and link it to Twitter, follow by sending the data using Web Socket and MQTT, after that using the switch node to alter the display message depending on the value I was getting for the input, and lastly creating a web page which include uploading images from using the file node.

### Conclusion
Conclusion for in class project 5. I was able to complete all the given tasks. The given task were to show the demo of each component that was presented to us in class and in the end integrate all those component together, Switch Node, Change Node, RBE Node, Range Node, HTTP input and output Node, File Node, using Web Socket Node and lastly using MQTT Node, to make one working program.