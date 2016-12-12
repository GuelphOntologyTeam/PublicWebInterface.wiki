# Population Stats
Purpose of Population Stats is to provide interactive UI interface for user to view the statistic and graph about specific topics.

User is able to pick interested topic and selected the criteria related to that topic to generate graph and table. Currently finished UI functionalities:
* Graph plotting 
* Table generation
* CSV download from the table on the page
* Graph png download from the page

-note: all these functions uses only one piece data from the backend Population team. Once it calls to get the json data, we use it for all graph plotting, table generation, csv download and graph download. It reduces multiple trips and server load.

# What need to to do next asap
Backend code from Population Analysis team is needed to move to server side endpoint api asap. It is bad design to write the Population Analysis engine as javascript. Javascript code will get downloaded to client side every time. And the internal code of Population Analysis engine will expose to user for potential security hack. Unless, make the Population Analysis engine server side javascript. And UI call it by url. Currently,Population Analysis team hasn't provide any url or api endpoint for Front End to connect. They choose to place their code in our end and let us call it directly. 

# Json Communication Format

 