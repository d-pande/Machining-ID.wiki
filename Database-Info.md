## Table Descriptions
* log
* log_machines
* machines
* new_table
* students
* students_machines


## Fully Clearing Database
### Clearing Logs
* delete from log_machines where machine_id > 0;
* delete from log where sid>0;

### Cleaning Students
* delete from students_machines where sid > 0;
* delete from students where student_id > 0;

