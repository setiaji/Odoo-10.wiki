` 1 select a.order_id, a.product_id, b.name
  2  from sale_order_line a
  3 
  4  inner join sale_order b on (a.order_id = b.id)
  5 
  6  group by a.order_id, a.product_id, b.name
  7  having count(a.order_id) > 1
  8  order by a.order_id --b.name 
`
and 
`23 select order_id, product_id
 24  from sale_order_line
 25  group by order_id, product_id
 26  having count(order_id) > 1
 27  order by order_id
`