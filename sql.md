```sql



create table reader(
    reader_id int auto_increment primary key ,
    reader_name varchar(100) not null ,
    phone varchar(15) UNIQUE,
    register_date DATE DEFAULT (CURRENT_DATE)
);

create table  book (
    book_id int primary key ,
    book_title varchar(150) not null ,
    author varchar(100),
    publish_year INT check ( publish_year > 1900 )
);

create table borrow(
    reader_Id int,
    book_id int,
    borrow_date DATE DEFAULT (CURRENT_DATE),
    return_date date default null,
    primary key (reader_Id,book_id),
    foreign key (reader_Id) references reader(reader_id),
    foreign key (book_id) references book (book_id)
);

alter table reader
add email varchar(255) unique;

ALTER TABLE book
MODIFY author VARCHAR(150);

ALTER TABLE borrow
ADD CONSTRAINT chk_return_date
CHECK (return_date >= borrow_date);


INSERT INTO reader (reader_name, phone, email)
VALUES
    ('Nguyen Van A', '0901234567', 'an.nguyen@gmail.com'),
    ('Trần Thị Bình', '0912345678', 'binh.tran@gmail.com'),
    ('Lê Minh Châu', '0923456789', 'chau.le@gmail.com');

insert book
values
    (101, 'Lập trình C căn bản','Nguyễn Văn A',  '2018'),
    (102, 'Cơ sở dữ liệu','Nguyễn Văn B',  '2020'),
    (103, 'Java','Nguyễn Văn C',  '2019'),
    (104, 'Hệ quản trị MySQL','Nguyễn Văn D',  '2021');




insert into borrow (reader_Id, book_id, return_date)
values
    (1,101, null ),
    (1,102, '2024-09-25' ),
    (2,103, null);


UPDATE borrow
SET return_date = '2024-10-01'
WHERE reader_id = 1;

UPDATE book
SET publish_year = 2023
WHERE publish_year >= 2021;

DELETE FROM borrow
WHERE borrow_date < '2024-09-18';


select * from book;
select * from reader;
select * from borrow;



```
