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