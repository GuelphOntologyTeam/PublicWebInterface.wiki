# Population Stats
Purpose of Population Stats is to provide interactive UI interface for user to view the statistic and graph about specific topics.

User is able to pick interested topic and selected the criteria related to that topic to generate graph and table. Currently finished UI functionalities:
* Graph plotting 
* Table generation
* CSV download from the table on the page
* Graph png download from the page
* Suggestion Topic (User can send the suggestion on the page - This functionality needs some setup: **see the Topic Suggestion Functionality Setup section**)

-note: all these functions uses only one piece data from the backend Population team. Once it calls to get the json data, we use it for all graph plotting, table generation, csv download and graph download. It reduces multiple trips and server load. Front End has 3 functions to interact with backend: populateTopics(), populateOptions(selecedTopic), populateData(dataRequest) in PublicAnalysisInterface.js 

# What need to to do next asap
Backend code from Population Analysis team is needed to be moved to server side endpoint api asap. It is bad design to write the Population Analysis engine as javascript. Javascript code will get downloaded to client side every time. And the internal code of Population Analysis engine will expose to user for potential security hack. Unless, make the Population Analysis engine server side javascript. And UI call it by url. Currently,Population Analysis team hasn't provide any url or api endpoint for Front End to connect. They choose to place their code in our end and let us call it directly. 

# Topic Suggestion Functionality Setup
* place suggestion.php to Apache server and update host url in those file
* Update From and To email addresses in suggestion.php (line #54, #59, #73)
* Update Ajax call base url in SuggestTopicModal.jsx (line #66)
* Configure smtp mail in apache server. For how to config it, see the link http://www.developerfiles.com/how-to-send-emails-from-localhost-mac-os-x-el-capitan/

Link to suggestion.php
https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/PublicStats/suggestion.php

Link to SuggestTopicModal.jsx
https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/PublicStats/SuggestTopicModal.jsx


# Json Communication Format

Post for plotting data

    Request:{
	"topic": "Cat Age",
	"options": {"region": "Canada","age": "1-2"}
    }

    Response: {
	"data":ChartData,
	"chartType": "BarChart",
	"title": "Number of Homeless Cat"
    }

Note: ChartData inside Response is a object ChartData has different format according to chart type

For Pie Chart and Donut Chart 

    [
        {
            value: 200,
            color:"#F7464A",
            highlight: "#FF5A5E",
            label: "Age 1-3"
        },
        {
            value: 500,
            color: "#46BFBD",
            highlight: "#5AD3D1",
            label: "Age 3-5"
        },
        {
            value: 800,
            color: "#FDB45C",
            highlight: "#FFC870",
            label: "Age 5-10"
        },
        {
            value: 1000,
            color: "#949FB1",
            highlight: "#A8B3C5",
            label: "Age 10+"
        }
    ]

For more data format see examples in the PublicAnalysisInterface.js https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/PublicStats/PublicAnalysisInterface.js
