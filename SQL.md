### update with select
use hsdata;
update payaccount inner join (SELECT count(*) as a , sum(price) as b ,payAccount FROM orderinfo where orderStatus = 4 group by payAccount) c SET payaccount.balance = c.b WHERE payaccount.name = c.payAccount;
