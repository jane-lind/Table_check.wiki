## Check that all orgs have been blasted against each other
```sql
SELECT q_org, COUNT(DISTINCT h_org)
FROM biblast
GROUP BY q_org;
```

## Check that all values are above cutoff
```sql
SELECT *
FROM biblast
WHERE (pident < 50 OR (q_cov + h_cov) < 130);
# NULL
```

## Check for duplicates
```sql
select q_org, q_seqkey, h_org, h_seqkey, count(*) as NumDuplicates
from biblast
group by q_org, q_seqkey, h_org, h_seqkey
having NumDuplicates > 1;

select q_org, q_seqkey, h_org, h_seqkey, pident, q_cov, h_cov, count(*) as NumDuplicates
from biblast
group by q_org, q_seqkey, h_org, h_seqkey, pident, q_cov, h_cov
having NumDuplicates > 1;
# NULL
````

## Check for one-directional hits
```sql
SELECT *
FROM biblast tb
LEFT JOIN biblast td
ON (tb.q_org=td.h_org AND tb.q_seqkey=td.h_seqkey AND tb.h_org=td.q_org AND tb.h_seqkey=td.q_seqkey)
HAVING td.pident IS NULL;
# NULL
```  

## Check for selfhits
```sql
SELECT COUNT(*) 
FROM biblast
WHERE q_org = h_org AND q_seqkey = h_seqkey;
# Number
```