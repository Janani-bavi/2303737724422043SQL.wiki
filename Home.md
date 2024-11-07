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





