# pd5081-DATAB-2
**Schema (MySQL v5.7)**

    
    CREATE TABLE patients (
        id INT PRIMARY KEY,
        name VARCHAR(255),
      age int,
      gender char(1)
    );
    
    INSERT INTO patients (id, name, age, gender)
    VALUES (1,'John Doe',30,'M'),
    (2,'Jane Smith',25,'F'),
    (3,'Alice Brown',35,'F'),
    (4,'Bob Johnson',40,'M'),
    (5,'Emma Wilson',50,'F'),
    (6,'Chris Taylor',45,'M'),
    (7,'Sophia Davis',28,'F');
    
    
    CREATE TABLE tests (
        test_id INT PRIMARY KEY,
      patient_id int,
        FOREIGN KEY (patient_id) REFERENCES patients(id),
      test_name varchar(255),
      result double,
      test_date date
    );
    
    
    
    
    INSERT INTO tests (test_id, patient_id, test_name, result, test_date)
    VALUES (1, 1, 'Blood Sugar', 85.50, '2023-10-01'),
    (2,1,'Cholesterol',200.00,'2023-10-03'),
    (3,2,'Blood Sugar',95.00,'2023-10-02'),
    (4,3,'Cholesterol',180.00,'2023-10-04'),
    (5,4,'Blood Sugar',120.00,'2023-10-05'),
    (6,5,'Cholesterol',210.00,'2023-10-06'),
    (7,5,'Blood Sugar',98.00,'2023-10-07'),
    (8,6,'Cholesterol',190.00,'2023-10-08'),
    (9,6,'Blood Sugar',110.00,'2023-10-09'),
    (10,7,'Blood Sugar',92.00,'2023-10-10'),
    (11,7,'Cholesterol',170.00,'2023-10-11'),
    (12,1,'Vitamin D',30.00,'2023-10-12'),
    (13,3,'Vitamin D',28.00,'2023-10-13'),
    (14,5,'Blood Sugar',105.00,'2023-10-14'),
    (15,2,'Cholesterol',190.00,'2023-10-15');
    

---

**Query #1**

    select name, result, test_date 
    from patients
    inner join tests 
    on tests.patient_id = patients.id
    where test_name = 'Blood Sugar'
    order by name;

| name         | result | test_date  |
| ------------ | ------ | ---------- |
| Bob Johnson  | 120    | 2023-10-05 |
| Chris Taylor | 110    | 2023-10-09 |
| Emma Wilson  | 98     | 2023-10-07 |
| Emma Wilson  | 105    | 2023-10-14 |
| Jane Smith   | 95     | 2023-10-02 |
| John Doe     | 85.5   | 2023-10-01 |
| Sophia Davis | 92     | 2023-10-10 |

---
**Query #2**

    
    
    select avg(result) as avg_blood_sugar
    from tests
    where test_name = 'Blood Sugar';

| avg_blood_sugar    |
| ------------------ |
| 100.78571428571429 |

---
**Query #3**

    
    
    select name, test_date
    from patients
    inner join tests 
    on tests.patient_id = patients.id
    where test_name = 'Cholesterol' 
    and result = 
    (select max(result) 
     from tests 
     where test_name = 'Cholesterol');

| name        | test_date  |
| ----------- | ---------- |
| Emma Wilson | 2023-10-06 |

---
**Query #4**

    
     
    select name, count(patient_id) total_tests
    from patients
    left join tests
    on tests.patient_id = patients.id
    group by 1;

| name         | total_tests |
| ------------ | ----------- |
| Alice Brown  | 2           |
| Bob Johnson  | 1           |
| Chris Taylor | 2           |
| Emma Wilson  | 3           |
| Jane Smith   | 2           |
| John Doe     | 3           |
| Sophia Davis | 2           |

---
**Query #5**

    
    
    select name, test_name, 
    case 
    when test_name = 'Blood Sugar' and result<100 
    then 'Normalny' 
    when test_name = 'Blood Sugar' and result>=00  
    then 'Wysoki'
    when test_name = 'Cholesterol' and result>=200
    then 'Wysoki'
    when test_name = 'Cholesterol' and result<200
    then 'Normalny'
    else null end as wynik
    from patients
    left join tests 
    on tests.patient_id = patients.id;

| name         | test_name   | wynik    |
| ------------ | ----------- | -------- |
| John Doe     | Blood Sugar | Normalny |
| John Doe     | Cholesterol | Wysoki   |
| John Doe     | Vitamin D   |          |
| Jane Smith   | Blood Sugar | Normalny |
| Jane Smith   | Cholesterol | Normalny |
| Alice Brown  | Cholesterol | Normalny |
| Alice Brown  | Vitamin D   |          |
| Bob Johnson  | Blood Sugar | Wysoki   |
| Emma Wilson  | Cholesterol | Wysoki   |
| Emma Wilson  | Blood Sugar | Normalny |
| Emma Wilson  | Blood Sugar | Wysoki   |
| Chris Taylor | Cholesterol | Normalny |
| Chris Taylor | Blood Sugar | Wysoki   |
| Sophia Davis | Blood Sugar | Normalny |
| Sophia Davis | Cholesterol | Normalny |

---
**Query #6**

    
    
    select name
    from patients
    inner join tests 
    on tests.patient_id = patients.id
    where test_name in ('Blood Sugar', 'Vitamin D')
    group by name
    having count(distinct test_name) = 2;

| name     |
| -------- |
| John Doe |

---

[View on DB Fiddle](https://www.db-fiddle.com/)
