# Tweet Analyzer

## Create a Twitter account

1. Create an account on Twitter ([https://twitter.com](https://twitter.com/))
2.  Make sure to have the phone number and email is updated in the account

## Create a Twitter developer Account

1.  Go to [https://developer.twitter.com/en](https://developer.twitter.com/en)
2.  Sign in with the Twitter account ( will be done automatically if you are logged into Twitter)
3. Apply for a Twitter developer account
4.  Fill up some basic details to get the essential access
5.  Accept the Developer Agreement and Policy
6.  Confirm the email verification. This will give you essential access. 
7. Now Create the app, give a unique name for the App
8. Once the app is created API key, API key Secret, and Bearer Token will be generated. Save it somewhere safe. Don't share it with anyone. Treat it like your password
9. Go back to the dashboard and apply for elevated access. You have to fill up the way the app will be used to get elevated access.
10. In the dashboard click on app settings, and store Access Token and Access Token Secret too.
Don't share it with anyone. Treat it like your password

## Installation

1. Create a virtual environment in Python
    
    It is recommended to create a virtual environment before starting the project. See the [link](https://docs.python.org/3/library/venv.html) to know how to create a virtual environment
    
2.  Install Streamlit
    
    We are building the Tweet Analyzer in Streamlit. Streamlit is an open-source python framework for building web apps. Install Streamlit by **pip** command. See the [link](https://docs.streamlit.io/library/get-started/installation) to know other ways of installing Stremlit
    
    ```python
    pip install streamlit
    ```
    
3.  Install tweepy
    
    To access Twitter API we are using Tweepy. Tweepy is an open-source Python package. Install Tweepy by **pip** command. See the [link](https://docs.tweepy.org/en/stable/install.html) to know other ways of installing Tweepy
    
    ```python
    pip install tweepy
    ```
    
4. Install plotly
    
    We also use plotly which is a plotting library that supports over 40 unique chart types covering a wide range of statistical, financial, geographic, scientific, and 3-dimensional use-cases. Install plotly by **pip** command. See the [link](https://plotly.com/python/getting-started/#installation) to know other ways of installing plotly.
    
    ```python
    pip install plotly==5.5.0
    ```
    

## Create a Simple Streamlit App

Create a Python file app.py and add the following code for creating a heading, text box and submit button.

```
import streamlit as st
st.header("Tweet Analyzer")
username = st.text_input("")
submit_button = st.button("Submit")

```

To run this app, type the commands **streamlit run app.py** in terminal. And the web browser will open to this page

![tweet0.png](Tweet%20Analyzer%20eaf0a1493fc6438e868952125ce3ab68/tweet0.png)

## Fetch user details of a user

To fetch the details of a user from Twitter, get **id** from the user name and we can use this id to fetch other details of the user in Tweepy

1. So let's create a tweet_analyzer directory and add a twitter_actions.py file to it. In twitter_action.py create a Tweepy client as shown. config is a python file where the API keys are stored 
2. The function get_user_id() will return the user_id from username 

```python
#twitter_actions.py
def get_client():
    client = tweepy.Client(bearer_token=config.BEARER_TOKEN,
                           consumer_key=config.CONSUMER_KEY,
                           consumer_secret=config.CONSUMER_SECRET,
                           access_token=config.ACCESS_TOKEN,
                           access_token_secret=config.ACCESS_TOKEN_SECRET, wait_on_rate_limit=True)
    return client

client = get_client()

def get_user_id(username):
    user = client.get_user(username=username)
    return user.data.id
```

3. Call this from the app.py file to get user_id

```python
#app.py
from tweet_analyzer import twitter_actions as ta
if submit_button:
	if not username:
	 st.warning("Please give an input")
	   st.stop()
	try:
	user_id = ta.get_user_id(username)
	except:
	st.error("User Not Found")
	st.stop()
	

```

4. With  user_id fetch data from twitter_actions module by calling respective functions.

```python
# app.py
#fetch data
        user = ta.user_details(username)
        
```

- **user** is a dictionary containing followers count, following count, description of a user

5. The user_details() function uses [get_user](https://docs.tweepy.org/en/v4.5.0/api.html#tweepy.API.get_user)() method in Tweepy to fetch details of a user. 

```python
#twitter_actions.py
def user_details(username):
    user = {}
    user_response = client.get_user(username=username, user_fields=['public_metrics', 'description', 'url'])
    user_metrics = user_response.data['public_metrics']
    user['description'] = user_response.data['description']
    user['followers'] = user_metrics['followers_count']
    user['following'] = user_metrics['following_count']
    return user
```

## Get Lists of a user

1. To get the lists owned, followed, and participated by the user, call the functions in twitter_actions.py as follows. 

```python
#app.py				
 list_owned = ta.get_lists_owned(user_id)
 list_followed = ta.get_lists_followed(user_id)
 list_membership  = ta.get_lists_membership(user_id)
```

- **list_owned** is a dictionary that contains lists owned by a user and no. of followers of each list
- **list_followed** is a dictionary that contains lists followed by a user and no. of followers of each list
- **list_membership** is a dictionary that contains lists that a user is a member of and no. of followers of each list

As an example **get_lists_owned**() is shown below. Similarly, the other two functions also use Tweepy methods to fetch data. Twwpy expansions are used to fetch followers count for each list. If the user does not own any list the function return False.

```python
#twitter_actions.py
def get_lists_owned(user_id):
    owned_list_dictionary = {}
    owned_list_response = client.get_owned_lists(user_id, expansions="owner_id", list_fields=["follower_count"])
    if owned_list_response.data is not None:
        for item in owned_list_response.data:
            owned_list_dictionary[str(item)] = item['follower_count']
        return owned_list_dictionary
    else:
        return False
```

## Get  Tweets

To get tweets from the user find_original_tweets(user_id) function is called in app.py

```python
tweets = get_tweets.find_original_tweets(user_id)
```

To get more than 100 tweets, [pagination](https://docs.tweepy.org/en/v4.5.0/pagination.html) in Tweepy is used. No retweets and comments are retrieved here. For each tweet we also fetch the number of likes, a number of  retweets, and date created.

```python
def pagination(user_id):
    responses = tweepy.Paginator(client.get_users_tweets, user_id,
                                 exclude='replies,retweets',
                                 max_results=100,
                                 expansions='referenced_tweets.id',
                                 tweet_fields=['created_at', 'public_metrics', 'entities'])
    return responses

def get_original_tweets(user_id):
    tweet_list = []
    responses = pagination(user_id)
    for response in responses:
        for tweets in response.data:
            tweet_list.append([tweets.text,
                               tweets['public_metrics']['like_count'],
                               tweets['public_metrics']['retweet_count'],
                               tweets['created_at'].date()])

    df = pd.DataFrame(tweet_list, columns=["Tweet", "Favourites", "Retweets", "Created"])
    return df
```

## Get Top Hashtags

find_hashtags(user_id) function returns top 10 hashtags by the user.

```python
#app.py
top_hashtags = ta.find_hashtags(user_id)
```

In the find_hashtags() function, we fetch **entities** along with all the tweets. And from the entity dictionary,  hashtags (if present) are stored in a hashtag_list. **top_10_hashtags()** will return most repeated 10 hashtags from this list. 

```python
def find_hashtags(user_id):
    hashtag_list = []
    responses = pagination(user_id)
    for response in responses:
        for tweets in response.data:
            if tweets['entities'] is not None:
                for key, value in tweets['entities'].items():
                    if key == 'hashtags':
                        for hashtag in value:
                            hashtag_list.append(hashtag['tag'])
    return pd.DataFrame(top_10_hashtags(hashtag_list), columns=['Hashtags', 'Count'])
```

## Displaying information

To display all the data fetched, display.py is created and the following methods are defined

- draw_divider: draws a line dividing sections
- display_user_profile: displays description, followers count, following count as markdown
- display_user_lists: displays followed, owned, participated lists as data frames. These data frames are sorted based on followers count
- def display_days_selector: Selects the number of days for which the engagement chart is to be displayed
- draw_engagement_chart: draws an engagement chart(explained in the next section) for past ‘n’ days selected by the user.

## Draw Engagement Chart

1. A file named visualization.py is created to write the logic to display the bar chart.

2. A function **find_engagement**() is defined which  will add an 'Engagement' column to the tweets data frame according to the formula

```python
#visualization.py
def find_engagement(original_tweets_df):
    original_tweets_df['Engagement'] = original_tweets_df['Favourites']*0.2 + original_tweets_df['Retweets']*0.8
    last_period_tweets = find_tweets_in_period(original_tweets_df,st.session_state['days'])[['Tweet','Engagement']]
    return last_period_tweets
```

3. From this new data frame, we filter only the tweets in the last ‘n’ days by calling the function find_tweets_in_period().
- This period of time is set by a session variable called ‘days’. Users will be provided with a selector to select the past ‘n’ number of days for which they want to display the engagement chart. Then start date is calculated by subtracting the number of days selected from today
- Then tweet data frame is filtered to fetch tweets between the start and end date. 

```python
#visualization.py
def find_time_period(days):
    end_date = datetime.datetime.now()
    start_date = datetime.datetime.now() - datetime.timedelta(days=st.session_state['days'])
    return start_date,end_date

def find_tweets_in_period(df,days):
    start_date,end_date = find_time_period(days)
    mask = (start_date.date() <= df['Created']) & (df['Created'] <= end_date.date())
    return df[mask]
```

**last_period_tweets** will contain tweets and engagement columns for tweets in a selected period of time.

In display.py, the draw_engagement() function calls  find_engagement() and displays the last_period tweets data frame as a plotly barchart.

```python
def draw_engagement_chart(tweets, c2):
    barchart_df = visualizations.find_engagement(tweets)
    if barchart_df.empty:
        c2.warning("No Tweets in the Selected Period")
    else:
        fig = px.bar(barchart_df, x=barchart_df['Tweet'], y=barchart_df['Engagement'],
                    title=f"Engagement Last {st.session_state['days']} Days")
        fig.update_xaxes(showticklabels=False)
        for ser in fig['data']:
            ser['hovertemplate'] = [str(custom_wrap(d)) for d in barchart_df['Tweet']]

        fig.update_layout(
            hoverlabel=dict(
                bgcolor="white",
                font_size=14,
            )
        )
        c2.plotly_chart(fig, use_container_width=True, height=800)
```
## Session managing
Since Streamlit runs the code from top to bottom every time we rerun, sessions need to be added to Streamlit. Otherwise when no. days are selected from the selector the page will be reset. So a session variable 'submit' is initially set to False. When the user presses the 'submit' button, set this variable to True. As long as the variable is True, tweets are read and the dashboard is displayed.
 
changing app.py as follows
```python
#app.py
if "submit" not in st.session_state:
    st.session_state['submit'] = False



if submit_button or st.session_state['submit']:
    st.session_state['submit'] = True 
    if not username:
        st.warning("Please give an input")
        st.stop()
    with st.spinner('Reading Tweets.'):
        try:
            user_id = ta.get_user_id(username)
        except:
            st.error("User Not Found")
            st.stop()
            
```