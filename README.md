sql:
CREATE TABLE tbl_Products (
    Id INT PRIMARY KEY IDENTITY,
    Name NVARCHAR(100),
    Description NVARCHAR(255),
    Price DECIMAL(18, 2),
    Quantity INT
);
