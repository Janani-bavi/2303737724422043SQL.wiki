1.CREATE TABLE student (id INT PRIMARY KEY,name VARCHAR(50),gender VARCHAR(10),grade CHAR(1), city VARCHAR(50));
![IMG_20241106_200905](https://github.com/user-attachments/assets/1dbfc52d-3226-4eff-9472-1031d1635e8f)
2.ALTER TABLE student ADD department VARCHAR(10);
![IMG_20241107_172018](https://github.com/user-attachments/assets/065bcbfe-8588-4f48-8096-1d542afbe159)
3.ALTER TABLE student ADD age INT;
![IMG_20241107_171951](https://github.com/user-attachments/assets/37220003-9c2f-4d5a-8970-09550d0c8bdf)
4.INSERT INTO student (id, name, gender, grade, city, department, age) VALUES 
(1, 'Ananya', 'Female', 'A', 'New York', 'csbs', 19),
(2, 'Bob', 'Male', 'B', 'Los Angeles', 'cse', 18),
(3, 'Charlie', 'Male', 'A', 'Chicago', 'Eee', 20),
(4, 'Diana', 'Female', 'C', 'Houston', 'aids', 19),
(5, 'Harini', 'Female', 'B', 'Phoenix', 'csbs', 20);
![IMG_20241107_173537](https://github.com/user-attachments/assets/c24ed4b2-f12b-4b88-8671-715a322e65bb)
5.SELECT *FROM student;SELECT name,age FROM student;
![IMG_20241107_174122](https://github.com/user-attachments/assets/8632307c-e04b-4c43-a477-74e3af36c808)
6.SELECT age FROM student WHERE age>18;
![IMG_20241107_174457](https://github.com/user-attachments/assets/0fc51902-b114-4f0b-9572-b8f4f62fc43f)
7.SELECT name,age FROM student WHERE age>18 AND department='csbs';
![image](https://github.com/user-attachments/assets/4193ca26-7da8-4b42-b355-091a62c299ce)
8. SELECT COUNT(*) AS total_students FROM student;
![image](https://github.com/user-attachments/assets/360e1689-12c4-4c93-a0be-8cd4d20caa6c)
9.SELECT AVG(age) AS average_age FROM student;
![image](https://github.com/user-attachments/assets/d13c64ec-bb07-4b63-a2ad-2d0d07f4c6d6)
10.SELECT MIN(age) AS youngest_age FROM student;
![image](https://github.com/user-attachments/assets/2e922ac1-ca67-4bb6-9da6-d07a165b4d71)
11.SELECT MAX(age) AS oldest_age FROM student;
![image](https://github.com/user-attachments/assets/3a34869d-944d-4494-a211-649a2f9bb083)
12.SELECT SUM(age) AS total_age FROM student;
![image](https://github.com/user-attachments/assets/203d3de2-f5b9-48e7-abfb-4ed7b885e5bc)
13.SELECT department, COUNT(*) AS department_count
FROM student
GROUP BY department;
![image](https://github.com/user-attachments/assets/879b0c7c-2db2-4984-aeb5-11bea7c950d8)
14.SELECT DISTINCT department FROM student;
![image](https://github.com/user-attachments/assets/d97d0f9f-cb2d-477e-bde4-4d989c798993)
15.SELECT UPPER(name) AS upper_name FROM student;
![image](https://github.com/user-attachments/assets/ad518bd0-0cf2-4eb5-88d2-ff2267f017ae)
16.SELECT LOWER(name) AS lower_name FROM student;
![image](https://github.com/user-attachments/assets/5bd0747b-f806-4954-8341-ac0e9e9248c3)
17.SELECT CONCAT(name, ' - ', department) AS name_department FROM student;
![image](https://github.com/user-attachments/assets/fb57e45d-2a62-49b7-b392-d89780c06e23)
18.SELECT ROUND(AVG(age), 1) AS rounded_avg_age FROM student;
![image](https://github.com/user-attachments/assets/bc025ff6-8736-4e1f-adbd-1d0451b29f28)
19.SELECT GETDATE() AS current_datetime;
![image](https://github.com/user-attachments/assets/5b554012-6eb9-46b9-8aee-469441fd37b7)
20.SELECT department, AVG(age) AS average_age
FROM student
WHERE age > 18
GROUP BY department;
![image](https://github.com/user-attachments/assets/e290bd24-0440-45a7-907d-0bab65100962)
21.SELECT * FROM student WHERE name LIKE 'A%';
![image](https://github.com/user-attachments/assets/fd65eabd-0354-4942-8e7c-171588d00dba)
22.SELECT * FROM student WHERE city = 'Phoenix';
![image](https://github.com/user-attachments/assets/56ab780f-3897-4d2a-a41e-20c51caf05ee)
23.SELECT name, grade FROM student WHERE grade = 'A';
![image](https://github.com/user-attachments/assets/02b455e7-4990-41b8-b2c7-69f718c6285b)
24.SELECT name, age FROM student WHERE department = 'csbs' AND age > 18;
![image](https://github.com/user-attachments/assets/448d687b-23c6-4944-bd3d-92670cd21d89)
25.UPDATE student SET grade = 'A' WHERE name = 'Bob';
select *from student;
![image](https://github.com/user-attachments/assets/e21d7c88-8d1c-48e3-ac21-8e467fd383f8)
26.DELETE FROM student WHERE id = 2;
SELECT * from student;
![image](https://github.com/user-attachments/assets/640c6baf-9050-46dc-82d4-4401e37d12d4)
27.SELECT * FROM student WHERE name LIKE '%an%';
![image](https://github.com/user-attachments/assets/f8a26bb5-194c-453f-a22c-52191c2e18d5)
28.SELECT grade, COUNT(*) AS grade_count FROM student GROUP BY grade;
![image](https://github.com/user-attachments/assets/e81463b6-18e1-4ad4-9578-f7e1711757b9)
29.SELECT name, age FROM student WHERE age > 18 ORDER BY age ASC;
![image](https://github.com/user-attachments/assets/f1215b6d-d9a4-4f75-aa37-7c789671bed5)
30.SELECT department, COUNT(*) AS department_count 
FROM student 
GROUP BY department 
HAVING COUNT(*) > 1;
![image](https://github.com/user-attachments/assets/9af104e7-0c7d-4fde-b1fc-1a9e5d2374c0)
31.SELECT CONCAT(name, ' from ', city) AS name_city FROM student;
![image](https://github.com/user-attachments/assets/a6a72aaa-6e97-47a1-ae2d-69974d9a4de0)
32.SELECT name, LENGTH(name) AS name_length FROM student;
![image](https://github.com/user-attachments/assets/443f9d71-f1f7-4ad2-b2b8-970b0c4e6200)
33.SELECT SUBSTRING(name, 1, 3) AS name_part FROM student;
![image](https://github.com/user-attachments/assets/877e6a6d-de09-44f4-b34d-6846f10e5565)
34.SELECT TRIM(name) AS trimmed_name FROM student;
![image](https://github.com/user-attachments/assets/7f53fe17-3ec6-4e5b-ac47-026948d9f977)
35.SELECT REPLACE(name, 'a', '@') AS replaced_name FROM student;
![image](https://github.com/user-attachments/assets/ce15a03b-1f19-477a-8349-166bcb2eabc3)
36.SELECT INSTR(name, 'a') AS position_of_a FROM student;
![image](https://github.com/user-attachments/assets/f24a61b1-b16c-4501-9345-0a98182c146d)
37.SELECT REVERSE(name) AS reversed_name FROM student;
![image](https://github.com/user-attachments/assets/bf163a76-ada1-43f5-b41a-060fa73b1b7d)
38.SELECT Student.name, Courses.course_name
FROM Student
INNER JOIN Courses ON Student.id = Courses.course_id
INNER JOIN courses ON Courses.course_id = Courses.course_id;
![image](https://github.com/user-attachments/assets/ee388841-4a50-4b8f-9fb4-24ce20d21d84)
39.SELECT student.name, courses.course_name
FROM student
LEFT JOIN student_courses ON student.id = student_courses.student_id
LEFT JOIN courses ON student_courses.course_id = courses.course_id;
![image](https://github.com/user-attachments/assets/796c8012-e265-49cc-8a60-acbae9f974fd)
40.SELECT student.name, courses.course_name
FROM student
LEFT JOIN student_courses ON student.id = student_courses.student_id
LEFT JOIN courses ON student_courses.course_id = courses.course_id
UNION
SELECT student.name, courses.course_name
FROM student
RIGHT JOIN student_courses ON student.id = student_courses.student_id
RIGHT JOIN courses ON student_courses.course_id = courses.course_id;
![image](https://github.com/user-attachments/assets/1cc171c3-8665-436d-b384-76a441df6983)
41.SELECT s1.name AS student_name, s2.name AS friend_name
FROM student s1
JOIN friends f ON s1.id = f.student1_id
JOIN student s2 ON f.student2_id = s2.id;
![image](https://github.com/user-attachments/assets/0a65149d-5beb-4d38-9f4f-070d2345a417)







