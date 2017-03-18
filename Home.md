# Team 5 Coffee Finder Wiki

# Group Members
Thomas Xu  
Garrett Wyler  
Jared Lowery  
Kaitlyn Kinerk

# Coffee Finder Web Application

[Heroku Deployment Link - Users](https://shrouded-shore-30021.herokuapp.com/home/users)  
[Heroku Deployment Link - Shops](https://shrouded-shore-30021.herokuapp.com/home/shops)  
[Heroku Deployment Link - Reviews](http://shrouded-shore-30021.herokuapp.com/home/reviews)  
[Heroku Shared API Link](https://shrouded-shore-30021.herokuapp.com/home/allshops/0)

# Available Service Endpoints

**User Service**

**Create:** [Create Test Script](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/create_user.sh)  
Test data object: [test_user.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_user.json)

**Read:** [Read Test Script](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/get_users.sh)

**Update:** [Update Test Script](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/update_user.sh)  
Test data object: [update_user.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/update_user.json)

**Delete:** [Delete Test Script](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/delete_user.sh)  
Test data object: [delete_user.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/delete_user.json)

**Coffee Shop Service**

**Create:** [Create Test Script - Shop 1](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/create_shop1.sh)  
Test data object: [1.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_shops/1.json) 
   
[Create Test Script - Shop 2](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/create_shop2.sh)  
Test data object: [2.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_shops/2.json) 
   
[Create Test Script - Shop 3](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/create_shop3.sh)  
Test data object: [3.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_shops/3.json) 
   
[Create Test Script - Shop 4](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/create_shop4.sh)  
Test data object: [4.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_shops/4.json) 
     
[Create Test Script - Shop 5](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/create_shop5.sh)   
Test data object: [5.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_shops/5.json)   

**Read:** [Read Test Script](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/get_shops.sh)  

**Update:** [Update Test Script](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/update_shop.sh)  
Test data object: [new_5.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_shops/new_5.json)  

**Delete:** [Delete Test Script](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/delete_shop.sh)    
Test data object: [delete_this.json](https://github.com/ReedRGale/tcss360_coffee_project/blob/master/src/scripts/test_shops/delete_this.json)   


  

# Meetings
2/11/17: 1 hour  
2/25/17: 45 minutes  
3/12/17: 30 minutes


# Pivotal Tracker

[Pivotal Tracker Project](https://www.pivotaltracker.com/n/projects/1970659)

# Showcase Feature Description

We will attempt to use geolocation to determine where a user is located and to tell the user how far away they are from or give the user directions to a given coffee shop. 

# Other features  

We added an algorithm to implement rating decay. When a user writes a review and adds coffee, food, and expense rankings, the weight of those rankings will decay each month. After approximately two years, the user's rankings will not affect the overall rankings of the shop. 
