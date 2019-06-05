--Oracle索引
--默认使用B+树

/*B树概念
**1. m阶B树,m指的是非根节点子树的最大数目
**2.与二叉树相比,B树使用多分支,从而使得树的高度比起二叉树变得矮胖,从而达到搜索时减少读写磁盘I/O次数,进而减少搜索的时间
*/

--B树和B+树的区别
--B+树与B树相比,B+树将所有数据都放在叶子节点,非叶子节点存放的是索引

CREATE TABLE t_emp(
empId INT NOT NULL,
empName VARCHAR(50),
empSalary INT);
ALTER TABLE t_emp ADD CONSTRAINT pk_emp PRIMARY KEY (empId);
CREATE INDEX ind_emp ON t_emp(empSalary,empName);

create table test_abc(
a INT,
b int,
c int,
d INT
);
SELECT * FROM test_abc;
CREATE INDEX ind_test_abc ON test_abc(a,b,c);

SELECT * FROM test_abc a ORDER BY a.a DESC;
SELECT * FROM test_abc WHERE a > 2;

--排序
--row_number() 顺序排序
--rank() 跳跃排序
--dense_rank() 连续排序
SELECT * FROM ( SELECT t_crt_tm, row_number() OVER(ORDER BY m.t_crt_tm DESC) AS paixu FROM web_vhlclm_main m ) t WHERE t.paixu = 3; 

DROP TABLE nba_allStar;
CREATE TABLE nba_allStar(
ID INT,
NAME VARCHAR(50),
score INT,
team VARCHAR(30));

INSERT INTO nba_allStar VALUES(1, 'Currey', 95, 'Warriors');
INSERT INTO nba_allStar VALUES(1, 'Tompson', 92, 'Warriors');
INSERT INTO nba_allStar VALUES(1, 'Green', 90, 'Warriors');
INSERT INTO nba_allStar VALUES(1, 'Durrent', 99, 'Warriors');
INSERT INTO nba_allStar VALUES(1, 'James', 98, 'Lakers');
INSERT INTO nba_allStar VALUES(1, 'Kobe', 98, 'Lakers');
INSERT INTO nba_allStar VALUES(1, 'Harden', 95, 'Rocket');

INSERT INTO nba_allStar VALUES(1, 'Paul', 92, 'Rocket');

SELECT * FROM nba_allStar;

SELECT ROWNUM, n.* FROM nba_allStar n ORDER BY n.score DESC;
SELECT name, score,row_number() OVER(ORDER BY n.score DESC) FROM nba_allStar n;

SELECT name, score, RANK() OVER (ORDER BY n.score DESC) FROM nba_allStar n;
SELECT name, score, dense_rank() OVER(ORDER BY n.score DESC) FROM nba_allStar n;
SELECT name, score, team,dense_rank() OVER(PARTITION BY n.team ORDER BY n.score DESC) FROM nba_allStar n;


--表分区 range, hash, etc
--自动分区使用的函数 numtoyminterval & numtodsinterval
DROP TABLE test_part;

CREATE TABLE Test_Part(
ID INT,
desc_part VARCHAR(50),
create_time DATE)
PARTITION BY RANGE (create_time) INTERVAL (NUMTOYMINTERVAL(1, 'month'))
(PARTITION part_t01 VALUES LESS THAN (to_date('2019-06-01', 'yyyy-mm-dd')));

SELECT * FROM test_part;
INSERT INTO test_part VALUES (1, 'part_05_31', to_date('2019-05-31 23:59:59', 'yyyy-mm-dd hh24:mi:ss'));
INSERT INTO test_part VALUES (1, 'part_05_31', to_date('2019-06-01 00:00:00', 'yyyy-mm-dd hh24:mi:ss'));

--查询表当前有多少分区
SELECT * FROM user_tab_partitions p WHERE p.table_name = UPPER('test_part');

SELECT SYSDATE, SYSDATE + NUMTOYMINTERVAL(1, 'year') FROM dual;
SELECT SYSDATE, SYSDATE + NUMTODSINTERVAL(1, 'hour') FROM dual; 
SELECT SYSDATE, SYSDATE + NUMTODSINTERVAL(1, 'second') FROM dual; 




 
