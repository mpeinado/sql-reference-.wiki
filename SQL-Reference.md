## Tables
### Creating Tables
Always check if a table exists before creating one

### Primary Keys
`CREATE TABLE Workout  ` 
`(  ` 
   `WorkoutID int NOT NULL,  ` 
   `CONSTRAINT WorkoutID PRIMARY KEY CLUSTERED (WorkoutID)  ` 
`);`  

## Transactions
### BEGIN TRANSACTION 
Starting point of transaction. Transaction ends with the COMMIT or ROLLBACK statement. 
Increments @@TRANCOUNT by 1 

## Insert
`IF EXISTS (SELECT * FROM Bookings WHERE FLightID = @Id)`

`BEGIN`

    `--UPDATE HERE`

`END`

`ELSE`

`BEGIN`

   `-- INSERT HERE`

`END`


## Temporary Tables in SQL Server 

`DECLARE @Fruits table`
`(`
	`FruitID Int, `
	`Name VARCHAR(40)`
`)`

`INSERT INTO @FRUITS`
`(`
	`FruitID,`
	`Name`
`)`
`VALUES `
`(`
	`1,`
	`'Apple'`
`)`

`SELECT * FROM @Fruits `


## Table Information
exec sp_help 'tableName'
