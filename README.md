# college-projects
#creating the employeeId and getting the highest salary


employeeNo=int(input("enter the number of employees:"))
dict={}
for i in range(employeeNo):
    employeeName=(input("enter the name of employee:"))
    salary=int(input("enter the salary of employee :$"))
    dict[employeeName]=salary

print(dict)
sal_list=list(dict.values())


def bubbleSort(arr):
    for i in range(len(arr)):
        swapped=False
        for j in range(len(arr)-i-1):
            if arr[j]>arr[j+1]:
                arr[j],arr[j+1]=arr[j+1],arr[j]
    return f"the maximum salary is $ {arr[-1]}"



print(bubbleSort(sal_list))
