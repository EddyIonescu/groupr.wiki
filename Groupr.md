# Groupr

## Concept
As an individual, I want to join groups for activities I am interested in. 

As a group, I want to quickly find adequate individuals to complete my group.

## Behaviors
### Registration
Individuals will register with firebase auth API. They will then provide a description of themselves. 

### Individual
Individuals will see a tinder-like stack of groups to join. They will swipe left on groups they are not interested in, and right on groups they are interested in.

### Group
Groups will see a similar, tinder-like stack of individuals who have swiped right on their group. They will swipe left on individuals they would not like to join, and right on individuals they would like to join. When a group swipes right on an individual, they are matched with that individual. They will receive the contact info of the individual, and the match will be considered confirmed (as both the group and the individual have 'swiped right'. If the pairing does not work, there will be a button allowing the search to continue, and so the stack of previously applied individuals still exists.

## Additional Details
### Groups searching for multiple individuals
A count will exist of the number of people a group wants to search for. Matching will continue until that number reaches zero.

### Groups as Individuals
Groups will be created by one individual, who will provide a number of people in the group, a number of people being searched for, and a group description.