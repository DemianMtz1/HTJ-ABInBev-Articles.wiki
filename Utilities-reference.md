## services.js

| Method   |      Description      | Return |
|----------|:-------------:|------:|
| postUser() |  Will return the user registration information and a JWT Token | String |
| postLogin() |  Will return the user credentials information and a JWT Token | Object {users} |
| getToken() |  Get your current token that is saved in your LocalStorage | String |
| getGlobalArticles() |  Will return all the articles using pagination as a reference to filter 20 articles | Object {articles} |
| getArticlesByFeed() |  Will return articles in base of your followed users | Object {articles} |
| getArticlesByTag() |   Will return articles by tag. This method used pagination to filter 20 articles| Object {articles} |
| getFavArticlesLengthByUser() |   Will return the total of your favorited articles| Number |
| getTags() |   Will return all the tags | [Tags] |
| getArticlesLengthByAuthor() |   Will return the total articles by the author | Number |
| getArticle() |   Will return the article details by slug | Object {article} |
| getSessionUserInfo() |   Will returns a User that's the current user | Object {user} |
| postArticle() |   Will post an article and returns a response | Object {article} |
| putUserInfo() |   Will update user information as password, username, email, image and bio | Object {user} |
| getComments() |   Will returns all the comments of any article filtered by slug | Object {comments} |
| postComment() |   Will post a comment in any article filtered by slug and returns the response | Object {comments} |
| deleteComment() |   If you are the author, will delete a comment of any article and returns the response | Object {comments} |
| deleteArticle() |   If you are the author, will delete the article filtered by slug | Object {article} |
| postFavoritedArticle() |   Will save as favorite any article | Object {article} |
| deleteFavoritedArticle() |   Will remove any article of your favorites articles | Object {article} |
| getIsFavoriteArticle() |   Will returns an article details to get if are saved as favorite  | Object {article} |
| getFavoriteArticles() |   Will returns all the articles saved as favorites of any user  | Object {article} |
| putArticle() |   Will update any article information filtered by slug  | Object {article} |
| postUser() |   Will register a user that pass the validations and returns a JWT Token  | Object {user} |
| postLogin() |  Will returns user information and a JWT Token | Object {user} |
| postFollowByUsername() |  Will following a user | Object {user} |
| deleteFollowByUsername() |  Will remove the follow from any user | Object {user} |
| getIsFollowing() |  Will returns a true boolean if you are following the filtered user| Boolean |

## validations.js

| Method   |      Description      | Return |
|----------|:-------------:|------:|
| showAlertSignIn() |  Will show an alert if one of the required fields are empty | Alert |
| showAlertSignUp() |  Will show an alert if one of the required fields are empty | Alert |
| showAlertCreateArticle() |   Will show an alert if one of the required fields are empty  | Alert |
| showAlertUpdate() |   Will show an alert if all the fields are empty  | Alert |
| showAlertComment() |  Will show an alert if all the fields are empty | Alert |
| validateEmptyValues() |  Will return a boolean if the value are empty  | Boolean |
| validateEmailFormat() |  Will return a false if the email ain't in the correct format| Boolean |
| filterValidTags() |  Will returns the tags with the correct format | [tags] |










