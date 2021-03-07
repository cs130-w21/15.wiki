**Blogalytics** is a blog platform that aims at providing users with text visualization and user behavior analytics. 

Have you ever been through the case that you thought the long blog is focusing on the thing you are searching for, 
but then after scrolling it until the end you still failed to find your point of interest? What a waste of time. 

With the form of a word cloud, **Blogalytics** displays the critical keywords of the blog you selected 
so that you can decide whether to read the entire post based on your interests on the keywords.

In addition, **Blogalytics** can display the behavior analytics of the readers of the blogs, 
so you as writers can gain a better understanding of which points of your blog are attracting the most
attention from your audience. This can be a good tool to help with composing your next blog.

**Let's get started!**

***

* **Installation help**  
    Before you start, make sure to download [Python](https://www.python.org/downloads/)
    * Windows  
    [code & screenshots here]
    * MacOS  
    In your terminal, type:  
    $ git clone https://github.com/cs130-w21/15.git  
    $ pip install virtualenv  

***

* **Launch help**

    * Windows  
    [code & screenshots here]  
    * MacOS  
    In your terminal, type:  
    $ virtualenv 15  
    $ source 15/bin/activate  
    $ cd 15 
    $ pip3 install spacy==2.3.5    
    $ pip3 install https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-2.3.0/en_core_web_sm-2.3.0.tar.gz <br/>
    $ pip3 install -r requirements.txt
    $ python3 manage.py makemigrations
    $ python3 manage.py migrate
    $ python3 manage.py createsuperuser  
    $ python3 manage.py runserver   
    Then, in your browser, enter localhost:8000<br/>
    You should be able to see a page like the following:<br/>
    ![View_after_lauching](https://github.com/cs130-w21/15/blob/master/wiki_pic/1_Lauch_view.png)



***

* **Register**  
    [code & screenshots here]

***

* **Personal page**

[code & screenshots here]

***

* **Post a blog**

[code & screenshots here]

***

* **View a blog**

[code & screenshots here]

***

* **View the user behavior analytics report**

[code & screenshots here]

***

* **View the word cloud**

[code & screenshots here]

***

* **Search for interest**

[code & screenshots here]

***