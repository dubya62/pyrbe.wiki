# Usage
python3 rbe_insert.py <c_source_file> <ir_file> <rule_database_file> <insert_line>

# Breakdown 
Given the following files: 
- filename of C source code 
- filename IR of that C file (given from the compiler) 
- filename of rule database 
- line number to insert on 

The script is meant to run on a Linux system since the primary tool to measure and extract performance metrics uses the built-in command "perf stat" with this script. This will be running on the backend 

