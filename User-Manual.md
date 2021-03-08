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
    Whenever you want to go back to this main home page, click the **HOME** button at the top of the page.



***

* **Register**  
    To register as a new user, click the **REGISTER** button at the top-right corner, scroll down,
    and you should be able to see a page like the following:<br/>
    ![Register_form](https://github.com/cs130-w21/15/blob/master/wiki_pic/1_Register_form.png)<br/>
    After successfully filling up the form, you will be directly direct to the login page.

***

* **Login**

    To better utilize Blogalytics, please kindly log in through the login page.<br/>
    You can click on the **LOGIN** button at the top-right corner of the main home page of Blogalytics.<br/>
    Simply try enter your username and password.<br/>
    The Login page has the form like the following:<br/>
    ![login](https://github.com/cs130-w21/15/blob/master/wiki_pic/3_Login.png)<br/>
    After logged in, you also have the option to log out.<br/>
    Click on the **LOGOUT** button at the top-right corner of the page.<br/>
    The home page you see after logged in should be looking like this:<br/>
    ![logout](https://github.com/cs130-w21/15/blob/master/wiki_pic/4_Logout.png)

***

* **Post a blog**

    On the home page after you logged in, click on the button **NEW POST** to post a blog.<br/>
    You would be direct to a page that looks like the following:<br/>
    ![post_blog](https://github.com/cs130-w21/15/blob/master/wiki_pic/5_post_blog.png)
    Simply just type in your post here and click the **POST** button!<br/>
    And you will be directed to the page of the blog you just posted.

***

* **View a blog**

    To view a certain blog, just click on the title of the blog and you will be directed to the page of the blog.<br/>
    After you move your mouse on the title and before you click it, you can see that the title changed color from black to blue.<br/>
    ![view_blog](https://github.com/cs130-w21/15/blob/master/wiki_pic/6_view_blog_blue.png)
    From the above image and a click, you should be able to see the post like this:<br/>
    ![the_blog_page](https://github.com/cs130-w21/15/blob/master/wiki_pic/6_the_page.png)
    You can also give a "like" to the current post you are viewing by clicking the button **LIKE**.
    

***

* **View the user behavior analytics report**

    Within the page of a blog, click on the button **GENERATE HEAT MAP**.<br/>
    Then you should be able to see a colorful view which is indicating the reader behavior of this post.<br/>
    Since this is a heat map, red hexagons mean that readers spent relatively more time on these positions, and blue ones mean that readers spent relatively less time on these positions.<br/>
    In the example post "Daenerys Targaryen", after clicking the button you should see something like the following:
    ![heatmap](https://github.com/cs130-w21/15/blob/master/wiki_pic/7_heat_map.png)
    Notice that the heat map generated for this post when you click the button **GENERATE HEAT MAP** could be different due to other readers reading this post after this user manual is completed.<br/>
    To return to the normal view of the blog without the heat map, just click on the button **GENERATE HEAT MAP** again.<br/>
    

***

* **View the word cloud**

    Blogalytics supports two different ways to view the word cloud for a certain post:<br/>
    1. The first one is viewing the word cloud from the home page/ search result page.<br/>
       You can view the word cloud for a certain post by clicking the button **SHOW WORD CLOUD** that is displayed under the excerpt of each post, and then a small image of the word cloud will be displayed. You can click on the button **HIDE WORD CLOUD** to choose to hide the word cloud. For the example post "Daenerys Targaryen", you should be able to see this:
       ![word_cloud](https://github.com/cs130-w21/15/blob/master/wiki_pic/8_word_cloud.png)
    2. The second one is viewing the word cloud from the blog page.<br/>
       You can view the word cloud for a certain post by clicking the button **SEE WORD CLOUD** that is displayed under the entire of each post on the page of the blog, and then you will be directed to the image of the word cloud. This display of the image is realtively large.

***

* **Search for interest**

     To search for blogs that correspond to your interest, click on the magnifier button at the top left corner of the home page.<br/>
     You should see that you can type in the keyword you want in the space that popped up:<br/>
     ![search](https://github.com/cs130-w21/15/blob/master/wiki_pic/9_search.png)
     After inputting the keyword, hit "ENTER" on the keyboard to view the result of the search.<br/>
     It should only display the blogs that contain the keyword.

***

* **Personal page**

    Aside from viewing blogs and posting blogs, Bloglytics also provide users with the functionality of deleting the blog posted by the user. <br/>
    By clicking the **PROFILE** button at the top, you are directed to your own personal page that only displays the blog posted by you.<br/> 
    You can then manage the blog from this page. <br/>
    By clicking on the title of a blog, you will be directed to the blog page in which you can view the word cloud and heat map.<br/>
    An example of the personal profile page looks like the following:
    ![profile_1](https://github.com/cs130-w21/15/blob/master/wiki_pic/10_profile_1.png)
    ![profile_2](https://github.com/cs130-w21/15/blob/master/wiki_pic/10_profile_2.png)

***

Congratulations on finishing the user manual! Have fun exploring our blog platform Blogalytics!