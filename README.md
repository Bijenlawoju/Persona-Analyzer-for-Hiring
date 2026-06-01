# Persona-Analyzer-for-Hiring
'''
A console-based personality assessment system built in C++ for evaluating candidates during recruitment. PAH uses the Big Five Personality Model (OCEAN) to generate structured, data-driven insights into candidates' behavioral and psychological traits.
Key Features:

Secure admin panel with XOR-encrypted login and lockout protection

Role-specific question management (add, view, delete) with Quick Sort ordering

Timed 25-question assessments (60s/question) with auto-skip on timeout

Stratified randomization via Mersenne Twister for fair, balanced test delivery

Trait scoring with LOW/MODERATE/HIGH band classification

BGI bar graph visualization of Big Five trait scores per candidate

File-based persistent storage — no external database required

'''
