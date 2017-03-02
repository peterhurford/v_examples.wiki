BOX 1:

```
spanning_tree

echo "0 | a:1 b:2 c:3" | vw --total 2 --node 0 --cache_file temp.cache --span_server ec2-52-41-29-219.us-west-2.compute.amazonaws.com --unique_id 1
```

BOX 2:

```
echo "0 | a:3 b:2 c:1" | vw --total 2 --node 1 --cache_file temp.cache --span_server ec2-52-41-29-219.us-west-2.compute.amazonaws.com --unique_id 1
```