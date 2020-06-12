# Tutorial
https://fopp.umsi.education/books/published/fopp/Sequences/StringsandLists.html#Strings
# Mutating methods in list
### append(item)
### insert(pos, item)
### reverse()
### sort()
### pop()
### del list[pos]
### remove(value)

# Non-mutating methods
### count(item)
### index(item)

## Difference between append and concatenation
append() - adds to the exiting list whereas concatenation (+ operator) creates a new list with the added element. So two mechanisms are quite different in nature in terms of memory usage.

## In-place concatenation and out-of-place concatenation
mylist = [88, 92, 102] ->original list  
mynewlist = mylist  -> mynewlist is an alias of mylist  
mylist += ['cat'] -> in-place concatenation, doesn't create a new list, hence the alias gets affected  
mylist += ['hello'] -> in-place concatenation, doesn't create a new list, hence the alias gets affected   
mylist += ['10'] -> in-place concatenation, doesn't create a new list, hence the alias gets affected  
mylist = mylist + ['100'] -> out of place concatenation, a new list is created and assigned to mylist, hence alias is not modified  
