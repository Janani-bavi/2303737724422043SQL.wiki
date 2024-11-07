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
![IMG_20241107_211437](https://github.com/user-attachments/assets/c00ccaad-908e-44d4-8a2a-1f6afc6f5b32)
8.SELECT *FROM student WHERE department='csbs' OR department='cse';
![IMG-20241107-WA0005](https://github.com/user-attachments/assets/2c3fbd54-d8b3-459b-b881-02536bda5f3b)
9.SELECT *FROM student WHERE department NOT IN ('aids','Eee');
![IMG-20241107-WA0006](https://github.com/user-attachments/assets/7510148a-f1fd-4a50-b018-404ed7048e7e)
10.SELECT *FROM student WHERE department  IN ('aids','Eee');
![IMG-20241107-WA0007](https://github.com/user-attachments/assets/6ec22e20-c300-430c-af50-d35de5f2ec60)
11.SELECT * FROM student WHERE age BETWEEN 18 AND 19;
![IMG-20241107-WA0008](https://github.com/user-attachments/assets/85c1e763-e042-4ed8-b8cf-4527527dee0e)
12.SELECT * FROM student WHERE name LIKE 'H%';
![IMG-20241107-WA0009](https://github.com/user-attachments/assets/c2028d52-eac4-4989-b856-57a0434d9f5a)
13.UPDATE student SET department= "ece" WHERE department = "Eee";
![IMG-20241107-WA0010](https://github.com/user-attachments/assets/c2ebc435-196d-441f-b158-430ec7198315)
14.DELETE from student WHERE id = 4;
![IMG-20241107-WA0011](https://github.com/user-attachments/assets/5274d6e5-0783-4f14-b5c8-a06e73c64e1a)
15.SELECT DISTINCT department FROM student;
![IMG-20241107-WA0012](https://github.com/user-attachments/assets/675c5406-4815-4f9b-ba9a-64e9774f9ea8)

