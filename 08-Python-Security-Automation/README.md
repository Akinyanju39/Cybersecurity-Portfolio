# Python Security Automation

## Project Overview

This project demonstrates how Python can be used to automate cybersecurity tasks, manage authorized IP addresses, and maintain access control lists.

The project applies programming and security automation concepts covered in the Google Cybersecurity Professional Certificate within a simulated training environment.

## Project Objectives

- Automate repetitive cybersecurity tasks.
- Read and modify files using Python.
- Identify and remove unauthorized IP addresses.
- Apply conditional statements and loops.
- Maintain accurate access control lists. 
- Reduce the potential for human error.

## Tools and Technologies

- Python
- Python File Handling
- Conditional Statements
- Loops and Lists
- Access Control Management
- Security Automation

## Simulated Security Scenario

An organization maintains an allow list containing IP addresses authorized to access restricted resources.

Certain IP addresses must be removed from the allow list because they are no longer authorized.

The objective is to develop a Python algorithm that automatically identifies and removes these IP addresses.

## 1. Define the File and Removal List

The following example defines the file containing authorized IP addresses and the IP addresses that must be removed.

```python
import_file = "allow_list.txt"

remove_list = [
    "192.0.2.10",
    "192.0.2.25",
    "192.0.2.40"
]
```

The IP addresses used in this example are reserved for documentation and simulation purposes.

## 2. Read the Allow List

The following code opens the file and reads its contents.

```python
with open(import_file, "r") as file:
    ip_addresses = file.read()
```

## 3. Convert the Contents into a List

The split() method converts the file contents into a Python list.

```python
ip_addresses = ip_addresses.split()
```

This allows individual IP addresses to be reviewed and modified.

## 4. Remove Unauthorized IP Addresses

A loop and conditional statement are used to identify and remove unauthorized IP addresses.

```python
for element in remove_list:
    while element in ip_addresses:
        ip_addresses.remove(element)
```

The conditional check prevents errors when an IP address is not present. The while loop also removes duplicate occurrences.

## 5. Update the Allow List

The remaining IP addresses are converted into a string and written back to the original file.

```python
ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)
```

## 6. Complete Python Script

```python
import_file = "allow_list.txt"

remove_list = [
    "192.0.2.10",
    "192.0.2.25",
    "192.0.2.40"
]

with open(import_file, "r") as file:
    ip_addresses = file.read()

ip_addresses = ip_addresses.split()

for element in remove_list:
    while element in ip_addresses:
        ip_addresses.remove(element)

ip_addresses = "\n".join(ip_addresses)

with open(import_file, "w") as file:
    file.write(ip_addresses)

print("IP allow list successfully updated.")
```

## Security Benefits

| Benefit | Description |
|---|---|
| Automation | Reduces repetitive manual tasks. |
| Accuracy | Reduces potential human error. |
| Access Control | Helps maintain authorized IP address lists. |
| Efficiency | Reduces the time required to update security records. |
| Consistency | Applies the same removal procedure each time. |

## Production Considerations

Before implementing this script in a production environment, additional safeguards should include:

- File backups.
- Input validation.
- Exception handling.
- Audit logging.
- Authorized change approval.
- Testing in a controlled environment.

## Skills Demonstrated

- Python Programming
- Security Automation
- File Handling
- Conditional Statements
- Loops and Lists
- Access Control Management
- Algorithm Development
- Analytical Problem-Solving

## Conclusion

This project demonstrates how Python can support cybersecurity operations by automating repetitive tasks and maintaining accurate access control records.

Security automation can improve operational efficiency, reduce human error, and support consistent security practices.
