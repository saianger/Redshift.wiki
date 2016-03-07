
# list distribution key and sort keys
select tablename,"column", type, encoding, distkey, sortkey, "notnull" 
from pg_table_def
where schemaname = 'xxcad';

# change search path
alter user awsanom set search_path to xxcad;
select schemaname, tablename,"column", type, encoding, distkey, sortkey, "notnull" 
from pg_table_def
where  schemaname = 'xxcad';

show search_path
select * from  SVV_TABLE_INFO 

select * from stl_load_errors order by starttime desc


select * 
from stv_recents
where status='Running';

cancel 19237;

select * from SVV_VACUUM_PROGRESS limit 10


select * from xxlq.mm_standard limit 100

select sum(mbytes) from (
select trim(pgdb.datname) as Database,
    trim(a.name) as Table, ((b.mbytes/part.total::decimal)*100)::decimal(5,2) as pct_of_total, b.mbytes, b.unsorted_mbytes
    from stv_tbl_perm a
    join pg_database as pgdb on pgdb.oid = a.db_id
    join (select tbl, sum(decode(unsorted, 1, 1, 0)) as unsorted_mbytes, count(*) as mbytes
    from stv_blocklist group by tbl) b on a.id=b.tbl
    join ( select sum(capacity) as  total
      from stv_partitions where part_begin=0 ) as part on 1=1
    where a.slice=0
    order by 3 desc, db_id, name
)


select * from xxlq.mm_aws_log
where runid = 233
order by msgts


select * from xxlq.mm_vw_publishers_standard_log_count limit 100
grant usage on LANGUAGE plpythonu to anompublic

drop function search_pattern ()
CREATE OR REPLACE FUNCTION search_pattern () RETURNS varchar(256) IMMUTABLE as $$
                  return 'NonBrand|Brand|Generic|GDN' 
$$ LANGUAGE plpythonu;



select * from pg_group;

select * from pg_user

create group read_only_group;

create user testuser1 password 'Testuser1'
in group read_only_group;
grant all on schema xxlq to group read_only_group;

GRANT SELECT ON TABLE xxlq.mm_ppg_ip TO testuser1;

grant usage on schema xxlq to testuser1

GRANT select ON TABLE xxlq.mm_vw_impression_log_tab TO  testuser1

SELECT 'GRANT SELECT ON TABLE '||schemaname||'.'||tablename||' TO GROUP select_group;' grant_sql
FROM pg_tables 
 WHERE schemaname IN ('xxcad')
 union all
 SELECT 'GRANT select ON TABLE '||schemaname||'.'||viewname||' TO GROUP select_group;' grant_sql
 FROM pg_views 
 WHERE schemaname IN ('xxcad')
 

GRANT SELECT ON TABLE xxcad.gdbm_bids TO analytics

select xid, starttime, sequence, text
from stl_ddltext where text like '%CREATE%' order by xid desc, sequence;




select xid, starttime, sequence, substring(text,1,40) as text
from stl_ddltext where text  order by xid desc, sequence;



