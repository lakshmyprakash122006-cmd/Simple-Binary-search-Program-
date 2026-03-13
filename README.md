# Simple-Binary-search-Program-
Data structure practical program 
# Binary Search (on sorted list)

def binary_search(arr, target):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid  # element found, return index
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1  # element not found

# Example usage
arr = [10, 20, 30, 40, 50, 60, 70]
target = int(input("Enter element to search: "))

index = binary_search(arr, target)
if index != -1:
    print(f"Element {target} found at index {index}")
else:
    print(f"Element {target} not found")
output:
Enter element to search: 40
Element 40 found at index 3
