`
select a.order_id, a.product_id, b.name
from sale_order_line a
  
inner join sale_order b on (a.order_id = b.id)
  
group by a.order_id, a.product_id, b.name
having count(a.order_id) > 1
order by a.order_id --b.name 
`
and 
`
select order_id, product_id
from sale_order_line
group by order_id, product_id
having count(order_id) > 1
order by order_id
`