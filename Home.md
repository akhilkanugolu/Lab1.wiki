Welcome to the Python Lab 1 wiki!

Team:2
1. Geetanjali Makineni, Class ID - 13
2. Akhil Teja Kanugolu, Class ID - 11

**Objective:**
The main objective of this assignment is to make one familiar about the basic concepts like Lists, Dictionaries, Web scraping, Multiple inheritance, Data Analysis using KNN , Multiple Linear Regression

Video Link:https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=d7b583f5-23b9-4d54-a4c0-ab7b0018499f

**Task1**:

1)Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.

```
#Calling Sublist function
def sublist(inp_list):
    list1=[]
    n=len(inp_list)
    for i in range(2**n):
        subset=[]
        for j in range(n):
            if (i&(1<<j))!=0:
                subset.append(inp_list[j])
        if subset not in list1:
            list1.append(subset)
    return list1[1:]
    
#Give Input list
input_list=[1,2,2]
print(sublist(input_list))
```
Output:
![](https://github.com/akhilkanugolu/Lab1/blob/master/q1.png)

2)Concatenate two dictionaries and sort the concatenated dictionary by value. 
```
#Concatination Using concate function
def concate(dict1, dict2): 
    result_dict = {**dict1, **dict2} 
    return result_dict 
      
# Driver code 
dict1 = {'p': 8, 'r': 5} 
dict2 = {'q': 2, 's': 9} 
dict3 = concate(dict1, dict2) 
print(dict3) 

#Sorting Based on Value
for key, value in sorted(dict3.items(), key=lambda item: item[1]):
    print("%s: %s" % (key, value))
```
Output:
![](https://github.com/akhilkanugolu/Lab1/blob/master/q2.png)

3)Python Program for Library Management System(eg: Student, Book, Faculty, Department etc.)(Use class, Inheritance, Method Overriding concepts