# Usage
python3 rbe_insert.py <c_source_file> <ir_file> <rule_database_file> <insert_line>

Arguments 
1. <c_source_file -> C code 
1. <ir_file> -> file that contains all of the IR tokens that have been through the compiler 
1. <rule_database_file> -> rule database file that contains the performance metrics 
1. <insert_line> -> line number to insert into the rule database 

# Data Flow 
Website -> Compiler -> IR tokens -> rbe_insert.py -> rule database (IR) -> Optimized -> decompile -> C source code

# How it works 
The script is going to be running on the backend, on a Linux system since the primary tool to measure and extract performance metrics uses the built-in command "perf stat" with this script. When the user submits a solution in C through the website on the frontend, it will go through the compiler and get converted to the list of IR tokens. The list of IR tokens file will be used in the rbe_insert.py script where it will extract the performance metrics from the perf stat command extract "Total Time" and "Cycles" from the perf stat command. The two extracted will be inserted into the rule database file for the optimizer to use to optimize the submitted C code. 

# Breakdown 
Given the following files: 
- filename of C source code 
- filename IR of that C file (given by the compiler) 
- filename of rule database 
- line number to insert on 

1. Compile C source file with gcc.
2. Run the compiled program (a.out) with the perf stat command to get the performance metrics (Total Time and Cycles).
3. Get inserted into the rule database. 

# Existing Database File 
"else if":1:2 eq "else { if }":3:4 

After inserting "elif" on line 1 of the rule database file with metrics 20 and 13 it would look like this: 
"elif":20:13 eq "else if":1:2 eq "else { if }":3:4

