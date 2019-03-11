create table BACKUP_TABLE parallel as
select /*+ parallel */ from MY_TABLE
where [archival criteria]

OR

alter session enable parallel dml; <br>
insert /*+ append parallel */ into BACKUP_TABLE 
select /*+ parallel */ from MY_TABLE
where [archival criteria]

