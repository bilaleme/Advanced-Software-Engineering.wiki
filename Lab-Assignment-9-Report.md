# Two public web services
As a first part, two public web services are mashed up into a single private service. One service is from knowledge graph 'uClassify' which returns the sentiment of the message. Another service is of the firebase API that records all the messages and their respective sentiments returned. The private web service is hosted on NodeJs platform which takes in an input text message and after getting it's sentiment, it stores the messages to firebase

![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%209/Documentation/1.JPG?raw=true)

<br><br>

![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%209/Documentation/2.JPG?raw=true)

<br><br>

# Application Details
At application side, there is an interface which consist of an input field and a button. the user writes his message on the input field and press the button beside it. The private NodeJS Service is called which is described above which returns the success message after successful storage in firebase. At client side all the firebase messages are visualized in table as well as the positive and negative sentiment trend is visualized on Google Chart.

![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%209/Documentation/5.JPG?raw=true)

<br><br>

![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%209/Documentation/3.JPG?raw=true)

<br><br>

![](https://github.com/bilaleme/Advanced-Software-Engineering/blob/master/Lab%20Assignment%209/Documentation/4.JPG?raw=true)