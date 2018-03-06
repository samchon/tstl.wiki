# Containers
## Linear Containers
<table>
	<tr>
		<th colspan="2"> Type </th>
		<th><code> Vector </code></th>
		<th><code> Deque </code></th>
		<th><code> List </code></th>
		<th><code> ForwardList </code></th>
	</tr>
	<tr>
		<td rowspan="4"> Capacities </td>
		<td> empty </td>
        <td><a href=""> empty </a></td>
        <td><a href=""> empty </a></td>
        <td><a href=""> empty </a></td>
        <td><a href=""> empty </a></td>
	</tr>
	<tr>
		<td> size </td>
        <td><a href=""> size </a></td>
        <td><a href=""> size </a></td>
        <td><a href=""> size </a></td>
        <td> X </td>
	</tr>
	<tr>
		<td> capacity </td>
        <td> X </td>
        <td><a href=""> capacity </a></td>
        <td> X </td>
        <td> X </td>
	</tr>
	<tr>
		<td> reserve </td>
        <td> X </td>
        <td><a href=""> reserve </a></td>
        <td> X </td>
        <td> X </td>
	</tr>
	<tr>
		<td rowspan="4"> Accessors </td>
		<td> front </td>
		<td><a href=""> front </a></td>
		<td><a href=""> front </a></td>
		<td><a href=""> front </a></td>
		<td><a href=""> front </a></td>
	</tr>
	<tr>
		<td> back </td>
		<td><a href=""> back </a></td>
        <td><a href=""> back </a></td>
        <td><a href=""> back </a></td>
        <td> X </td>
	</tr>
	<tr>
		<td> at </td>
		<td><a href=""> at </a></td>
		<td><a href=""> at </a></td>
		<td> X </td>
		<td> X </td>
	</tr>
	<tr>
		<td><font color="red"> set </font></td>
		<td><a href=""> set </a></td>
		<td><a href=""> set </a></td>
		<td> X </td>
		<td> X </td>
	</tr>
	<tr>
		<td rowspan="4"> Iterators </th>
		<td> begin </td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
	</tr>
	<tr>
		<td> end </td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
	</tr>
	<tr>
		<td> rbegin </td>
		<td><a href=""> rbegin </a></td>
		<td><a href=""> rbegin </a></td>
		<td><a href=""> rbegin </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td> rend </td>
		<td><a href=""> rend </a></td>
		<td><a href=""> rend </a></td>
		<td><a href=""> rend </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td rowspan="9"> Modifiers </td>
		<td> assign </td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
	</tr>
	<tr>
		<td> clear </td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
	</tr>
	<tr>
		<td> swap </td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
	</tr>
	<tr>
		<td> insert </td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert_after </a></td>
	</tr>
	<tr>
		<td> erase </td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase_after </a></td>
	</tr>
	<tr>
		<td> push_back </td>
		<td><a href=""> push_back </a></td>
		<td><a href=""> push_back </a></td>
		<td><a href=""> push_back </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td> pop_back </td>
		<td><a href=""> pop_back </a></td>
		<td><a href=""> pop_back </a></td>
		<td><a href=""> pop_back </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td> push_front </td>
		<td> X </td>
		<td><a href=""> push_front </a></td>
		<td><a href=""> push_front </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td> pop_front </td>
		<td> X </td>
		<td><a href=""> pop_front </a></td>
		<td><a href=""> pop_front </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td rowspan="7"> List Algorithms </td>
		<td> splice </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> splice </a></td>
		<td><a href=""> splice_after </a></td>
	</tr>
	<tr>
		<td> remove </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> remove </a></td>
		<td><a href=""> remove </a></td>
	</tr>
	<tr>
		<td> remove_if </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> remove_if </a></td>
		<td><a href=""> remove_if </a></td>
	</tr>
	<tr>
		<td> unique </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> unique </a></td>
		<td><a href=""> unique </a></td>
	</tr>
	<tr>
		<td> merge </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> merge </a></td>
		<td><a href=""> merge </a></td>
	</tr>
	<tr>
		<td> sort </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> sort </a></td>
		<td><a href=""> sort </a></td>
	</tr>
	<tr>
		<td> reverse </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> reverse </a></td>
		<td><a href=""> reverse </a></td>
	</tr>
</table>



## Associative Containers
<table>
	<tr>
		<th rowspan="2" colspan="2"> Categories </th>
		<th colspan="4"> Tree-based Associative Containers </th>
		<th colspan="4"> Hash-based Associative Containers </th>
	</tr>
	<tr>
		<th colspan="2"><code> &lt;set&gt; </code></th>
		<th colspan="2"><code> &lt;map&gt; </code></th>
		<th colspan="2"><code> &lt;unordered_set&gt; </code></th>
		<th colspan="2"><code> &lt;unordered_map&gt; </code></th>
	</tr>
	<tr>
		<th colspan="2"> Type </th>
		<th><code> TreeSet </code></th>
		<th><code> TreeMultiSet </code></th>
		<th><code> TreeMap </code></th>
		<th><code> TreeMultiMap </code></th>
		<th><code> HashSet </code></th>
		<th><code> HashMultiSet </code></th>
		<th><code> HashMap </code></th>
		<th><code> HashMultiMap </code></th>
	</tr>
	<tr>
		<td rowspan="3"> Capacities </td>
		<td> empty </td>
		<td><a href=""> empty </a></td>
		<td><a href=""> empty </a></td>
		<td><a href=""> empty </a></td>
		<td><a href=""> empty </a></td>
		<td><a href=""> empty </a></td>
		<td><a href=""> empty </a></td>
		<td><a href=""> empty </a></td>
		<td><a href=""> empty </a></td>
	</tr>
	<tr>
		<td> size </td>
		<td><a href=""> size </a></td>
		<td><a href=""> size </a></td>
		<td><a href=""> size </a></td>
		<td><a href=""> size </a></td>
		<td><a href=""> size </a></td>
		<td><a href=""> size </a></td>
		<td><a href=""> size </a></td>
		<td><a href=""> size </a></td>
	</tr>
	<tr>
		<td> reserve </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> reserve </a></td>
		<td><a href=""> reserve </a></td>
		<td><a href=""> reserve </a></td>
		<td><a href=""> reserve </a></td>
	</tr>
	<tr>
		<td rowspan="8"> Accessors </td>
		<td> find </td>
		<td><a href=""> find </a></td>
		<td><a href=""> find </a></td>
		<td><a href=""> find </a></td>
		<td><a href=""> find </a></td>
		<td><a href=""> find </a></td>
		<td><a href=""> find </a></td>
		<td><a href=""> find </a></td>
		<td><a href=""> find </a></td>
	</tr>
	<tr>
		<td> count </td>
		<td><a href=""> count </a></td>
		<td><a href=""> count </a></td>
		<td><a href=""> count </a></td>
		<td><a href=""> count </a></td>
		<td><a href=""> count </a></td>
		<td><a href=""> count </a></td>
		<td><a href=""> count </a></td>
		<td><a href=""> count </a></td>
	</tr>
	<tr>
		<td><font color="red"> has </font></td>
		<td><a href=""> has </a></td>
		<td><a href=""> has </a></td>
		<td><a href=""> has </a></td>
		<td><a href=""> has </a></td>
		<td><a href=""> has </a></td>
		<td><a href=""> has </a></td>
		<td><a href=""> has </a></td>
		<td><a href=""> has </a></td>
	</tr>
	<tr>
		<td><font color="red"> get </font></td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> get </a></td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> get </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td><font color="red"> set </font></td>
		<td><a href=""> set </a></td>
		<td> X </td>
		<td><a href=""> set </a></td>
		<td> X </td>
		<td><a href=""> set </a></td>
		<td> X </td>
		<td><a href=""> set </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td> lower_bound </td>
		<td><a href=""> lower_bound </a></td>
		<td><a href=""> lower_bound </a></td>
		<td><a href=""> lower_bound </a></td>
		<td><a href=""> lower_bound </a></td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
	</tr>
	<tr>
		<td> upper_bound </td>
		<td><a href=""> upper_bound </a></td>
		<td><a href=""> upper_bound </a></td>
		<td><a href=""> upper_bound </a></td>
		<td><a href=""> upper_bound </a></td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
	</tr>
	<tr>
		<td> equal_range </td>
		<td><a href=""> equal_range </a></td>
		<td><a href=""> equal_range </a></td>
		<td><a href=""> equal_range </a></td>
		<td><a href=""> equal_range </a></td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
	</tr>
	<tr>
		<td rowspan="4"> Iterators </th>
		<td> begin </td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
		<td><a href=""> begin </a></td>
	</tr>
	<tr>
		<td> end </td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
		<td><a href=""> end </a></td>
	</tr>
	<tr>
		<td> rbegin </td>
		<td><a href=""> rbegin </a></td>
		<td><a href=""> rbegin </a></td>
		<td><a href=""> rbegin </a></td>
		<td><a href=""> rbegin </a></td>
		<td><a href=""><font color="red"> rbegin </font></a></td>
		<td><a href=""><font color="red"> rbegin </font></a></td>
		<td><a href=""><font color="red"> rbegin </font></a></td>
		<td><a href=""><font color="red"> rbegin </font></a></td>
	</tr>
	<tr>
		<td> rend </td>
		<td><a href=""> rend </a></td>
		<td><a href=""> rend </a></td>
		<td><a href=""> rend </a></td>
		<td><a href=""> rend </a></td>
		<td><a href=""><font color="red"> rend </font></a></td>
		<td><a href=""><font color="red"> rend </font></a></td>
		<td><a href=""><font color="red"> rend </font></a></td>
		<td><a href=""><font color="red"> rend </font></a></td>
	</tr>
	<tr>
		<td rowspan="10"> Modifiers </td>
		<td> assign </td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
		<td><a href=""> assign </a></td>
	</tr>
	<tr>
		<td> clear </td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
		<td><a href=""> clear </a></td>
	</tr>
	<tr>
		<td> swap </td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
		<td><a href=""> swap </a></td>
	</tr>
	<tr>
		<td><font color="orange"> merge </font></td>
		<td><a href=""> merge </a></td>
		<td> X </td>
		<td><a href=""> merge </a></td>
		<td> X </td>
		<td><a href=""> merge </a></td>
		<td> X </td>
		<td><a href=""> merge </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td> insert </td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
		<td><a href=""> insert </a></td>
	</tr>
	<tr>
		<td> erase </td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
		<td><a href=""> erase </a></td>
	</tr>
	<tr>
		<td> emplace </td>
		<td><a href=""> emplace </a></td>
		<td><a href=""> emplace </a></td>
		<td><a href=""> emplace </a></td>
		<td><a href=""> emplace </a></td>
		<td><a href=""> emplace </a></td>
		<td><a href=""> emplace </a></td>
		<td><a href=""> emplace </a></td>
		<td><a href=""> emplace </a></td>
	</tr>
	<tr>
		<td> emplace_hint </td>
		<td><a href=""> emplace_hint </a></td>
		<td><a href=""> emplace_hint </a></td>
		<td><a href=""> emplace_hint </a></td>
		<td><a href=""> emplace_hint </a></td>
		<td><a href=""> emplace_hint </a></td>
		<td><a href=""> emplace_hint </a></td>
		<td><a href=""> emplace_hint </a></td>
		<td><a href=""> emplace_hint </a></td>
	</tr>
	<tr>
		<td><font color="orange"> extract </font></td>
		<td><a href=""> extract </a></td>
		<td> X </td>
		<td><a href=""> extract </a></td>
		<td> X </td>
		<td><a href=""> extract </a></td>
		<td> X </td>
		<td><a href=""> extract </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td><font color="orange"> insert_or_assign </font></td>
		<td><a href=""> insert_or_assign </a></td>
		<td> X </td>
		<td><a href=""> insert_or_assign </a></td>
		<td> X </td>
		<td><a href=""> insert_or_assign </a></td>
		<td> X </td>
		<td><a href=""> insert_or_assign </a></td>
		<td> X </td>
	</tr>
	<tr>
		<td rowspan="4"> Observers </td>
		<td> key_comp </td>
		<td><a href=""> key_comp </a></td>
		<td><a href=""> key_comp </a></td>
		<td><a href=""> key_comp </a></td>
		<td><a href=""> key_comp </a></td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
	</tr>
	<tr>
		<td> value_comp </td>
		<td><a href=""> value_comp </a></td>
		<td><a href=""> value_comp </a></td>
		<td><a href=""> value_comp </a></td>
		<td><a href=""> value_comp </a></td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
	</tr>
	<tr>
		<td> hash_function </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> hash_function </a></td>
		<td><a href=""> hash_function </a></td>
		<td><a href=""> hash_function </a></td>
		<td><a href=""> hash_function </a></td>
	</tr>
	<tr>
		<td> key_eq </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> key_eq </a></td>
		<td><a href=""> key_eq </a></td>
		<td><a href=""> key_eq </a></td>
		<td><a href=""> key_eq </a></td>
	</tr>
	<tr>
		<td rowspan="6"> Buckets </td>
		<td> bucket </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> bucket </a></td>
		<td><a href=""> bucket </a></td>
		<td><a href=""> bucket </a></td>
		<td><a href=""> bucket </a></td>
	</tr>
	<tr>
		<td> bucket_count </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> bucket_count </a></td>
		<td><a href=""> bucket_count </a></td>
		<td><a href=""> bucket_count </a></td>
		<td><a href=""> bucket_count </a></td>
	</tr>
	<tr>
		<td> bucket_size </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> bucket_size </a></td>
		<td><a href=""> bucket_size </a></td>
		<td><a href=""> bucket_size </a></td>
		<td><a href=""> bucket_size </a></td>
	</tr>
	<tr>
		<td> rehash </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> rehash </a></td>
		<td><a href=""> rehash </a></td>
		<td><a href=""> rehash </a></td>
		<td><a href=""> rehash </a></td>
	</tr>
	<tr>
		<td> load_factor </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> load_factor </a></td>
		<td><a href=""> load_factor </a></td>
		<td><a href=""> load_factor </a></td>
		<td><a href=""> load_factor </a></td>
	</tr>
	<tr>
		<td> max_load_factor </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td> X </td>
		<td><a href=""> max_load_factor </a></td>
		<td><a href=""> max_load_factor </a></td>
		<td><a href=""> max_load_factor </a></td>
		<td><a href=""> max_load_factor </a></td>
	</tr>
</table>