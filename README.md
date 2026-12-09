# Portfolio-Example-1
This is an overview for an issue with refactoring an issue with a clients template for their business cards in which it was roughly ~$90,000 in revenue for the order. Formatting was no auto shrinking based on character length in which I went in and adjusted to meet the clients demand. 

#LAZARD

#Adjustment 
// Adjusted for title to be a max of 6 and then to auto shrink formatting based on character length entered
ifs(len(phTitleOne)>39 or len(phTitleTwo)>39 or len(phTitleThree)>39,     "<font fontsize='3'><stylerun wrap='false'>" & phTitleOne & "</stylerun></font>",     ifs(len(phTitleOne)>35 or len(phTitleTwo)>35 or len(phTitleThree)>35,         "<font fontsize='5'><stylerun wrap='false'>" & phTitleOne & "</stylerun></font>",         "<font fontsize='6'><stylerun wrap='false'>" & phTitleOne & "</stylerun></font>"     ) ) & ifs(phTitleTwo<>"",     "<br/>" & ifs(len(phTitleOne)>39 or len(phTitleTwo)>39 or len(phTitleThree)>39,         "<font fontsize='3'><stylerun wrap='false'>" & phTitleTwo & "</stylerun></font>",         ifs(len(phTitleOne)>35 or len(phTitleTwo)>35 or len(phTitleThree)>35,             "<font fontsize='5'><stylerun wrap='false'>" & phTitleTwo & "</stylerun></font>",             "<font fontsize='6'><stylerun wrap='false'>" & phTitleTwo & "</stylerun></font>"         )     ),     "" ) & ifs(phTitleThree<>"",     "<br/>" & ifs(len(phTitleOne)>39 or len(phTitleTwo)>39 or len(phTitleThree)>39,         "<font fontsize='3'><stylerun wrap='false'>" & phTitleThree & "</stylerun></font>",         ifs(len(phTitleOne)>35 or len(phTitleTwo)>35 or len(phTitleThree)>35,             "<font fontsize='5'><stylerun wrap='false'>" & phTitleThree & "</stylerun></font>",             "<font fontsize='6'><stylerun wrap='false'>" & phTitleThree & "</stylerun></font>"         )     ),     "" )







