# Gradebook_GPA_Calculator

Student Gradebook & GPA Calculator

A Python gradebook where professors add assignments, weighted grading categories and scores. The program calculates final percentages, letter grades and GPA, rejects bad inputs, and produces a pandas report with class averages, grade distribution and students at risk.

Team: Ella Neupaver & Heidi Paradis
Course: Python Programming: Fundamentals and Algorithms, Pair-Programming Project

Features
Weighted categories: each course sets its own weights (e.g. Homework 30%, Exams 50%, Project 20%), and they must add up to 100.
Letter grades and GPA: final percentages are converted to letter grades (A to F), then to GPA on a 4.0 scale, weighted by course credits.
Input validation: the program rejects:
scores above the max points (e.g. 110 out of 100) or below 0
letters or text where a number should go (e.g. "A" or "ninety")
categories that don't exist in the course
students who aren't enrolled
category weights that don't add up to 100
Class rank: students are sorted by GPA using bubble sort.
Pandas report:
every student's final grade and letter in each course
class averages per course
grade distribution (count of each letter grade)
summary statistics of final percentages
students at risk (below 70% in a course or GPA below 2.0)
export to gradebook_report.csv
Interactive menu: a professor can type in new scores and view the updated report.
