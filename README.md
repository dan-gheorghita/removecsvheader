# removeCsvHeader.py

**Code Analysis: removeCsvHeader.py**

**Summary:** This Python script removes the header from all CSV files in the current working directory and saves the modified CSV files in a new directory named "headerRemoved".

**Step-by-Step Explanation:**

1. **Importing Modules:** The script starts by importing two built-in Python modules:
	* `csv` for reading and writing CSV files.
	* `os` for interacting with the file system.
2. **Creating a Directory:** The script creates a new directory named "headerRemoved" in the current working directory, if it does not already exist, using the `os.makedirs()` function with the `exist_ok=True` parameter.
3. **Looping through CSV Files:** The script loops through every file in the current working directory using `os.listdir('.')`. It skips files that do not end with the `.csv` extension.
4. **Removing Header from CSV Files:** For each CSV file, the script:
	* Opens the