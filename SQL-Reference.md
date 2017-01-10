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



