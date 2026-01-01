use LibraryDB

-------Database Project Part 2

--adds extra books, members, and loans to meet requirements.
--Add more books (reach 20)
INSERT INTO book (ISBN, title, genre, price, shelf_location, LIB_id)
VALUES
('9786666666662','SQL Basics','reference',18,'f1',1),
('9787777777777','Advanced SQL','reference',28,'f2',1),
('9788888888888','Fairy Tales','children',12,'g1',2),
('9789999999999','Mystery Night','fiction',22,'g2',2),
('9781010101010','Oman Culture','non-fiction',26,'h1',3),
('9781111111122','Programming C','reference',30,'h2',3),
('9781212121212','Kids Math','children',10,'i1',4),
('9781313131313','Science Fun','children',14,'i2',4),
('9781414141414','World History','non-fiction',35,'j1',1),
('9781515151515','English Grammar','reference',20,'j2',2),
('9781616161616','Short Stories','fiction',17,'j3',3),
('9781717171717','Data Analysis','reference',32,'j4',4),
('9781818181818','AI Basics','reference',40,'k1',1),
('9781919191919','Novel Time','fiction',19,'k2',2),
('9782020202020','Geography','non-fiction',27,'k3',3);

select*from Book

--Add more members (reach 10)
INSERT INTO member (full_name, email, phone_number, membership_start_date)
VALUES
('salim rashid','salim@gmail.com','96611111','2023-06-01'),
('huda ali','huda@gmail.com','96622222','2023-06-10'),
('maha said','maha@gmail.com','96633333','2023-07-01'),
('yusuf khalfan','yusuf@gmail.com','96644444','2023-07-15'),
('layla hamdan','layla@gmail.com','96655555','2023-08-01');

select*from Member

--Add more loans (reach 15)
INSERT INTO loan (loan_date, MEM_id, B_id, due_date, status)
VALUES
('2024-02-01',405,1,'2024-02-15','returned'),
('2024-02-03',407,2,'2024-02-17','overdue'),
('2024-02-05',408,3,'2024-02-19','issued'),
('2024-02-07',409,4,'2024-02-21','overdue'),
('2024-02-09',410,5,'2024-02-23','issued'),
('2024-02-11',1,1011,'2024-02-25','returned'),
('2024-02-13',2,1012,'2024-02-27','issued'),
('2024-02-15',3,1013,'2024-03-01','overdue'),
('2024-02-17',4,1014,'2024-03-03','issued'),
('2024-02-19',5,1015,'2024-03-05','returned');

select*from loan

--Section 1: Complex Queries with Joins

--1. Library Book Inventory Report :

--Display library name, total number of books, number of available books, and number of books currently on loan for each library.  

select 
       l.name as Library_name,
	   count(b.book_id) as total_book,
	   sum(CASE WHEN b.availabilitystatus=1 THEN 1 ELSE 0 END) AS available_books,
	   sum(CASE WHEN b.availabilitystatus=0 THEN 1 ELSE 0 END) AS books_on_loan
	
from Library l
left join Book b
on l.library_id=b.LIB_id
GROUP BY  l.name

--2. Active Borrowers Analysis 

--List all members who currently have books on loan (status = 'Issued' or 'Overdue'). Show member name, email, book title, loan date, due date, and current status.  

select m.full_name as Member_Name,
       m.email,
	   b.title as Book_title,
	   l.loan_date,
	   l.due_date,
	   l.status
from loan l
inner join Member m
on l.MEM_id = m.member_id
inner join book b
on  l.B_id = b.book_id
WHERE l.status IN ('issued', 'overdue');


---3. Overdue Loans with Member Details 
--Retrieve all overdue loans showing member name, phone number, book title, library name, days overdue (calculated as difference between current date and due date), and any fines paid for that loan.  

SELECT 
    m.full_name AS member_name,
    m.phone_number,
    b.title AS book_title,
    lbr.name AS library_name,
    DATEDIFF(DAY, l.due_date, GETDATE()) AS days_overdue,
    ISNULL(SUM(p.amount), 0) AS fines_paid
FROM loan l
JOIN member m
    ON l.MEM_id = m.member_id
JOIN book b
    ON l.B_id = b.book_id
JOIN library lbr
    ON b.LIB_id = lbr.library_id
LEFT JOIN payment p
    ON p.LON_date = l.loan_date
   AND p.MEM_id = l.MEM_id
   AND p.B_id = l.B_id
WHERE l.status = 'overdue'
GROUP BY 
    m.full_name,
    m.phone_number,
    b.title,
    lbr.name,
    l.due_date;

--4. Staff Performance Overview 
--For each library, show the library name, staff member names, their positions, and count of books managed at that library.  

--add position to staff table
ALTER TABLE Staff
ADD Position VARCHAR(50) DEFAULT 'Librarian';
---- 2. Update positions for existing staff
UPDATE Staff
SET position = 'Head Librarian'
WHERE staff_id = 1;

UPDATE Staff
SET position = 'Assistant Librarian'
WHERE staff_id = 2;

UPDATE Staff
SET position = 'Cataloguer'
WHERE staff_id = 3;

UPDATE Staff
SET position = 'Archivist'
WHERE staff_id = 4;

-- 3. Verify
SELECT * FROM Staff;


--then:

select l.name as Library_name,
       s.full_name as staff_names,
	   s.Position,
	   count (b.book_id) as books_managed
from Library l
inner join staff s
on l.library_id=s.LIB_id
LEFT JOIN Book b
ON l.library_id = b.LIB_id
GROUP BY l.name, s.full_name, s.position

--
--5. Book Popularity Report 
--Display books that have been loaned at least 3 times. Include book title, ISBN, genre, total number of times loaned, and average review rating (if any reviews exist). 

-- Add more loans for book 1
INSERT INTO Loan (loan_date, MEM_id, B_id, due_date, status)
VALUES 
(GETDATE(), 407, 1, DATEADD(DAY, 14, GETDATE()), 'issued'),
(GETDATE(), 408, 1, DATEADD(DAY, 14, GETDATE()), 'issued');

select   b.title AS book_title,
         b.ISBN,
		 b.genre,
		 count (l.B_id) as Total_Loans,
		 avg(r.rating * 1.0) as average_review_rating
from Book b
inner join loan l
on b.book_id=l.B_id
left join review r 
on b.book_id=r.B_id
GROUP BY b.title, b.ISBN, b.genre
having count(l.B_id)>=3


--6. Member Reading History 
--Create a query that shows each member's complete borrowing history including: member name, book titles borrowed (including currently borrowed and previously returned), loan dates, return dates, and any reviews they left for those books.  

SELECT
    m.full_name AS Member_Name,
    b.title AS Book_Title,
    l.loan_date AS Loan_Date,
    l.due_date AS Due_Date,
    l.return_date AS Return_Date,
    r.rating AS Review_Rating,
    r.comments AS Review_Comments
FROM Member m
JOIN Loan l ON m.member_id = l.MEM_id
JOIN Book b ON l.B_id = b.book_id
LEFT JOIN Review r 
    ON m.member_id = r.MEM_id 
    AND b.book_id = r.B_id
ORDER BY m.full_name, l.loan_date;

--7. Revenue Analysis by Genre 
--Calculate total fine payments collected for each book genre. Show genre name, total number of loans for that genre, total fine amount collected, and average fine per loan. 
select b.genre as Genre_Name,
       COUNT(l.B_id) AS Total_Loans,
       SUM(p.amount) AS Total_Fine_Collected,
       AVG(p.amount) AS Avg_Fine_Per_Loan
from Book b
JOIN Loan l ON b.book_id = l.B_id
LEFT JOIN Payment p 
    ON l.loan_date = p.LON_date 
    AND l.MEM_id = p.MEM_id 
    AND l.B_id = p.B_id
GROUP BY b.genre



----Section 2: Aggregate Functions and Grouping

--8. Monthly Loan Statistics
--Generate a report showing the number of loans issued per month for the current year. Include month name, total loans, total returned, and total still issued/overdue
select 
     DATENAME(month,loan_date) as Month_Name,
	 MONTH(loan_date) AS Month_Number,
	 count(*) as total_loans,
	 SUM(CASE WHEN status = 'returned' THEN 1 ELSE 0 END) AS Total_Returned,
     SUM(CASE WHEN status IN ('issued','overdue') THEN 1 ELSE 0 END) AS Total_Issued_Overdue
from loan
where year (loan_date)=year(GETDATE())
GROUP BY MONTH(loan_date),DATENAME(month,loan_date)


--9. Member Engagement Metrics 
--For each member, calculate: total books borrowed, total books currently on loan, total fines paid, and average rating they give in reviews. Only include members who have borrowed at least one book. 
SELECT
    m.full_name AS Member_Name,
    COUNT(l.B_id) AS Total_Books_Borrowed,
    SUM(CASE WHEN l.return_date IS NULL THEN 1 ELSE 0 END) AS Currently_On_Loan,
    SUM(p.amount) AS Total_Fines_Paid,
    AVG(r.rating * 1.0) AS Avg_Review_Rating
FROM Member m
JOIN Loan l ON m.member_id = l.MEM_id
LEFT JOIN Payment p 
    ON l.loan_date = p.LON_date AND l.MEM_id = p.MEM_id AND l.B_id = p.B_id
LEFT JOIN Review r 
    ON l.MEM_id = r.MEM_id AND l.B_id = r.B_id
GROUP BY m.full_name
HAVING COUNT(l.B_id) >= 1

--10. Library Performance Comparison 
--Compare libraries by showing: library name, total books owned, total active members (members with at least one loan), total revenue from fines, and average books per member. 
SELECT
    L.name AS Library_Name,
    COUNT(DISTINCT B.book_id) AS Total_Books,
    COUNT(DISTINCT LN.MEM_id) AS Active_Members,
    ISNULL(SUM(P.amount),0) AS Total_Revenue,
    CASE 
        WHEN COUNT(DISTINCT LN.MEM_id) = 0 THEN 0
        ELSE CAST(COUNT(DISTINCT B.book_id) AS DECIMAL(10,2)) / COUNT(DISTINCT LN.MEM_id)
    END AS Avg_Books_Per_Member
FROM Library L
LEFT JOIN Book B ON B.LIB_id = L.library_id
LEFT JOIN Loan LN ON LN.B_id = B.book_id
LEFT JOIN Payment P ON P.B_id = B.book_id AND P.MEM_id = LN.MEM_id AND P.LON_date = LN.loan_date
GROUP BY L.name;


--11. High-Value Books Analysis 
--Identify books priced above the average book price in their genre. Show book title, genre, price, genre average price, and difference from average. 
SELECT
    B.title as Book_title,
    B.genre,
    B.price,
    G.Avg_Price AS Genre_Avg_Price,
    B.price - G.Avg_Price AS Diff_From_Avg
FROM Book B
JOIN (
    SELECT genre, AVG(price) AS Avg_Price
    FROM Book
    GROUP BY genre
) G ON B.genre = G.genre
WHERE B.price > G.Avg_Price
ORDER BY B.genre, B.price DESC;

--12. Payment Pattern Analysis 
--Group payments by payment method and show: payment method, number of transactions, total amount collected, average payment amount, and percentage of total revenue.  
SELECT
    payment_method,
    COUNT(*) AS Num_Transactions,
    SUM(amount) AS Total_Amount,
    AVG(amount) AS Avg_Payment,
    CAST(SUM(amount) * 100.0 / (SELECT SUM(amount) FROM payment) AS DECIMAL(5,2)) AS Percent_of_Total
FROM payment
GROUP BY payment_method
ORDER BY Total_Amount DESC;



---Section 3: Views Creation
--13. vw_CurrentLoans 
--A view that shows all currently active loans (status 'Issued' or 'Overdue') with member details, book details, loan information, and calculated days until due (or days overdue).  

CREATE VIEW vw_CurrentLoans AS
SELECT
    l.loan_date,
    l.due_date,
    l.status,
    m.member_id,
    m.full_name AS member_name,
    m.email AS member_email,
    b.book_id,
    b.title AS book_title,
    b.genre AS book_genre,
    b.price AS book_price,
    DATEDIFF(DAY, GETDATE(), l.due_date) AS days_until_due
FROM loan l
JOIN member m ON l.mem_id = m.member_id
JOIN book b ON l.b_id = b.book_id
WHERE l.status IN ('issued', 'overdue');
GO

--to show the result:
 select*from vw_CurrentLoans 


 --14. vw_LibraryStatistics 
--A comprehensive view showing library-level statistics including total books, available books, total members, active loans, total staff, and total revenue from fines.  

CREATE VIEW vw_LibraryStatistics AS
SELECT
    l.library_id,
    l.name AS library_name,
    COUNT(b.book_id) AS total_books,
    SUM(CASE WHEN b.availabilitystatus = 1 THEN 1 ELSE 0 END) AS available_books,
    COUNT(DISTINCT ln.mem_id) AS total_members,
    COUNT(CASE WHEN ln.status IN ('issued', 'overdue') THEN 1 END) AS active_loans,
    COUNT(s.staff_id) AS total_staff,
    ISNULL(SUM(p.amount), 0) AS total_revenue
FROM library l
LEFT JOIN book b ON b.lib_id = l.library_id
LEFT JOIN loan ln ON ln.b_id = b.book_id
LEFT JOIN staff s ON s.lib_id = l.library_id
LEFT JOIN payment p ON p.b_id = b.book_id AND p.mem_id = ln.mem_id AND p.lon_date = ln.loan_date
GROUP BY l.library_id, l.name;
GO

--to show the result:
SELECT * 
FROM vw_LibraryStatistics

---15. vw_BookDetailsWithReviews 
--A view combining book information with aggregated review data (average rating, total reviews, latest review date) and current availability status. 

CREATE VIEW vw_bookdetailswithreviews AS
SELECT
    b.book_id,
    b.title AS book_title,
    b.genre,
    b.price,
    b.availabilitystatus,
    COUNT(r.rating) AS total_reviews,
    AVG(CAST(r.rating AS DECIMAL(3,2))) AS avg_rating,
    MAX(r.review_date) AS latest_review_date
FROM book b
LEFT JOIN review r ON b.book_id = r.b_id
GROUP BY
    b.book_id,
    b.title,
    b.genre,
    b.price,
    b.availabilitystatus;
GO
--to show the result:
SELECT * 
FROM vw_bookdetailswithreviews

----------
--Section 4: Stored Procedures

--16. sp_IssueBook 
--Input Parameters: MemberID, BookID, DueDate  
--Functionality:  
--• Check if book is available 
--• Check if member has any overdue loans 
--• If validations pass, create a new loan record and update book availability 
--• Return appropriate success or error message 

--first:
UPDATE Book
SET availabilitystatus = 0
WHERE book_id = 1;

CREATE PROCEDURE sp_IssueBook
    @MemberID INT,
    @BookID INT,
    @DueDate DATE
AS
BEGIN
    SET NOCOUNT ON;

    begin try
    begin transaction;

    -- Check if book exists and is available
    IF NOT EXISTS (SELECT 1 FROM Book WHERE book_id = @BookID and availabilitystatus='1')
    BEGIN
        Rollback transaction;
        select 'Book is not availabel' as message
        RETURN;
    END


    --Check if member has overdue loans
    IF EXISTS (
        SELECT 1 FROM Loan
        WHERE MEM_id = @MemberID
          AND status = 'overdue'
    )
    BEGIN
           Rollback transaction;
           select 'Member has overdue loans. Cannot issue new book.' as message
  
        RETURN;
    END

 

    -- Insert loan record
    INSERT INTO Loan (loan_date, MEM_id, B_id, due_date, status)
    VALUES (GETDATE(), @MemberID, @BookID, @DueDate, 'issued');

    -- Update book availability
    UPDATE Book
    SET availabilitystatus = 0
    WHERE book_id = @BookID;

    commit transaction;
  select 'Book issued successfully.' as message;
END try

begin catch
if @@TRANCOUNT>0
      Rollback transaction;

  select ERROR_MESSAGE() as ErrorMessage;

end catch
end;


--to see the result
EXEC sp_IssueBook
    @MemberID = 405,
    @BookID = 1,
    @DueDate ='2025-01-20';

     
---17. sp_ReturnBook 
--Input Parameters: LoanID, ReturnDate  
--Functionality:  
--• Update loan status to 'Returned' and set return date 
--• Update book availability to TRUE 
--• Calculate if there's a fine (e.g., $2 per day overdue) 
--• If fine exists, automatically create a payment record with 'Pending' status 
--• Return total fine amount (if any) 


--first:
ALTER TABLE Payment
ADD status VARCHAR(20) DEFAULT 'Pending';

--
INSERT INTO Payment (MEM_id, B_id, LON_date, amount, payment_date, payment_method, status)
VALUES (405, 1, '2024-02-01', 4.00, '2025-12-31', NULL, 'Pending');
--


CREATE PROCEDURE sp_ReturnBook
    @MEM_ID INT,
    @B_ID INT,
    @ReturnDate DATE
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        DECLARE @DueDate DATE,
                @Status NVARCHAR(20),
                @DaysOverdue INT,
                @FineAmount DECIMAL(10,2),
                @LoanDate DATE;

        -- Get loan details
        SELECT TOP 1
            @LoanDate = loan_date,
            @DueDate = due_date,
            @Status = status
        FROM Loan
        WHERE MEM_id = @MEM_ID
          AND B_id = @B_ID
          AND status IN ('issued','overdue')
        ORDER BY loan_date DESC;

        IF @LoanDate IS NULL
        BEGIN
            ROLLBACK TRANSACTION;
            SELECT 'Active loan not found for this member and book.' AS message;
            RETURN;
        END

        -- Update loan: set status to returned and return_date
        UPDATE Loan
        SET status = 'returned',
            return_date = @ReturnDate
        WHERE MEM_id = @MEM_ID
          AND B_id = @B_ID
          AND loan_date = @LoanDate;

        -- Update book availability
        UPDATE Book
        SET availabilitystatus = 1
        WHERE book_id = @B_ID;

        -- Calculate fine
        SET @DaysOverdue = DATEDIFF(DAY, @DueDate, @ReturnDate);
        IF @DaysOverdue > 0
        BEGIN
            SET @FineAmount = @DaysOverdue * 2;
	
            -- Insert payment record
            INSERT INTO Payment (MEM_id, B_id, LON_date, amount,status)
            VALUES (@MEM_ID, @B_ID, @LoanDate, @FineAmount, 'Pending');
        END
        ELSE
            SET @FineAmount = 0;

        COMMIT TRANSACTION;

        SELECT @FineAmount AS TotalFine;

    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION;

        SELECT ERROR_MESSAGE() AS ErrorMessage;
    END CATCH
END

select *from payment  ---to check if status is added
--to see the result
EXEC sp_ReturnBook
    @MEM_ID = 405,
    @B_ID = 1,
    @ReturnDate = '2025-12-31';


 --18. sp_GetMemberReport 
--Input Parameters: MemberID  
--Output: Multiple result sets showing:  
--• Member basic information 
--• Current loans (if any) 
--• Loan history with return status 
--• Total fines paid and any pending fines 
--• Reviews written by the member 

CREATE PROCEDURE sp_GetMemberReport
    @MemberID INT
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        
        -- 1. Member Basic Information
      
        SELECT 
            member_id,
            full_name,
            email,
            phone_number,
            membership_start_date
        FROM Member
        WHERE member_id = @MemberID;

        -- 2. Current Loans (status = issued/overdue)
    
        SELECT 
            l.loan_date,
            l.due_date,
            l.status,
            b.book_id,
            b.title AS book_title,
            b.genre,
            b.price
        FROM Loan l
        INNER JOIN Book b ON l.B_id = b.book_id
        WHERE l.MEM_id = @MemberID
          AND l.status IN ('issued', 'overdue');

      
        -- 3. Loan History (all loans)
      
        SELECT
            l.loan_date,
            l.due_date,
            l.return_date,
            l.status,
            b.book_id,
            b.title AS book_title,
            b.genre,
            b.price
        FROM Loan l
        INNER JOIN Book b ON l.B_id = b.book_id
        WHERE l.MEM_id = @MemberID
        ORDER BY l.loan_date DESC;

    
        -- 4. Fines: Total paid and pending
      
        SELECT
            SUM(CASE WHEN 1=1 THEN amount ELSE 0 END) AS TotalFines -- all payments
        FROM Payment
        WHERE MEM_id = @MemberID;

        -- Optional: split by pending and paid if you have a status column
        -- Since your Payment table has no status, all fines are included

     
        -- 5. Reviews written by the member
      
        SELECT
            r.review_date,
            r.rating,
            r.comments,
            b.book_id,
            b.title AS book_title,
            b.genre
        FROM Review r
        INNER JOIN Book b ON r.B_id = b.book_id
        WHERE r.MEM_id = @MemberID
        ORDER BY r.review_date DESC;

    END TRY
    BEGIN CATCH
        SELECT ERROR_MESSAGE() AS ErrorMessage;
    END CATCH
END


--to see the result

EXEC sp_GetMemberReport @MemberID = 405;


--19. sp_MonthlyLibraryReport 
--Input Parameters: LibraryID, Month, Year  
--Output: Comprehensive report showing:  
--• Total loans issued in that month 
--• Total books returned in that month 
--• Total revenue collected 
--• Most borrowed genre 
--• Top 3 most active members (by number of loans)

CREATE PROCEDURE sp_MonthlyLibraryReport
    @LibraryID INT,
    @Month INT,
    @Year INT
AS
BEGIN
    SET NOCOUNT ON;

    BEGIN TRY
        -- 1. Total loans issued in that month
        SELECT 
            COUNT(l.B_id) AS TotalLoansIssued
        FROM Loan l
        INNER JOIN Book b ON l.B_id = b.book_id
        WHERE b.LIB_id = @LibraryID
          AND MONTH(l.loan_date) = @Month
          AND YEAR(l.loan_date) = @Year;

        -- 2. Total books returned in that month
        SELECT 
            COUNT(l.B_id) AS TotalBooksReturned
        FROM Loan l
        INNER JOIN Book b ON l.B_id = b.book_id
        WHERE b.LIB_id = @LibraryID
          AND l.return_date IS NOT NULL
          AND MONTH(l.return_date) = @Month
          AND YEAR(l.return_date) = @Year;

        -- 3. Total revenue collected (payments) in that month
        SELECT 
            ISNULL(SUM(p.amount), 0) AS TotalRevenue
        FROM Payment p
        INNER JOIN Book b ON p.B_id = b.book_id
        WHERE b.LIB_id = @LibraryID
          AND MONTH(p.payment_date) = @Month
          AND YEAR(p.payment_date) = @Year;

        -- 4. Most borrowed genre
        SELECT TOP 1
            b.genre,
            COUNT(l.B_id) AS LoansCount
        FROM Loan l
        INNER JOIN Book b ON l.B_id = b.book_id
        WHERE b.LIB_id = @LibraryID
          AND MONTH(l.loan_date) = @Month
          AND YEAR(l.loan_date) = @Year
        GROUP BY b.genre
        ORDER BY COUNT(l.B_id) DESC;

        -- 5. Top 3 most active members (by number of loans)
        SELECT TOP 3
            m.member_id,
            m.full_name,
            COUNT(l.B_id) AS LoansCount
        FROM Loan l
        INNER JOIN Book b ON l.B_id = b.book_id
        INNER JOIN Member m ON l.MEM_id = m.member_id
        WHERE b.LIB_id = @LibraryID
          AND MONTH(l.loan_date) = @Month
          AND YEAR(l.loan_date) = @Year
        GROUP BY m.member_id, m.full_name
        ORDER BY COUNT(l.B_id) DESC;

    END TRY
    BEGIN CATCH
        SELECT ERROR_MESSAGE() AS ErrorMessage;
    END CATCH
END

--to see the result

EXEC sp_MonthlyLibraryReport
    @LibraryID = 1,
    @Month = 12,
    @Year = 2025;


    -----------
    ---Testing Evidence 
--For each stored procedure, provide at least 2 test cases: 
--• One successful execution 
--• One that demonstrates error handling or validation

--Q16 – sp_IssueBook
--Test Case 1 – Successful Execution:
EXEC sp_IssueBook
    @MemberID = 405,
    @BookID = 3,
    @DueDate = '2025-12-15';

 
 --Test Case 2 – Error Handling:

EXEC sp_IssueBook
    @MemberID = 405,
    @BookID = 1, -- Already issued to this member
    @DueDate = '2025-12-20';


   --- Q17 – sp_ReturnBook

--Test Case 1 – Successful Execution:

EXEC sp_ReturnBook
    @MEM_ID = 405,
    @B_ID = 2,
    @ReturnDate = '2026-12-20'


 -- Test Case 2 – Error Handling:

EXEC sp_ReturnBook
    @MEM_ID = 405,
    @B_ID = 10,  -- No active loan for this book
    @ReturnDate = '2025-12-20';


--Q18 – sp_GetMemberReport

--Test Case 1 – Successful Execution:

EXEC sp_GetMemberReport @MemberID = 405;


--Test Case 2 – Error/Empty Data Handling:

EXEC sp_GetMemberReport @MemberID = 999;  -- Nonexistent member


--Q19 – sp_MonthlyLibraryReport

--Test Case 1 – Successful Execution:

EXEC sp_MonthlyLibraryReport
    @LibraryID = 1,
    @Month = 12,
    @Year = 2025;



  --Test Case 2 – Error/Empty Data Handling:

EXEC sp_MonthlyLibraryReport
    @LibraryID = 999,  -- Nonexistent library
    @Month = 12,
    @Year = 2025;