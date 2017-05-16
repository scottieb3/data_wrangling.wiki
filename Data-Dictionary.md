# Orders

1 row per order initiated on our platform

<table>
<tr>
<td><b>field</b></td>
<td><b>type</b></td>
<td><b>definition</b></td>
<td><b>example</b></td></b>
</tr>
<tr>
  <td>completed_status</td>
  <td>varchar</td>
  <td>What happened to the order?</td>
  <td>['completed', 'on_hold']</td>
</tr>
<tr>
  <td>state</td><td>varchar</td><td>US State, 2-letter abbrev</td><td>'TN'</td>
</tr>
<tr>
  <td>company_id</td><td>int</td><td>unique identifier for company (our customer)</td><td>1</td>
</tr>
<tr>
  <td>notary_id</td><td>int</td><td>unique identifier for notary matched</td><td>41768</td>
</tr>
<tr>
  <td>total_notary_fee</td><td>int</td><td>how much the notary was paid.  This is set by the *company*</td><td>[100, 80]</td>
</tr>
<tr>
  <td>city</td><td>varchar</td><td>city where signing occurred</td><td>'Nashville'</td>
</tr>
<tr>
  <td>appointment_date</td><td>date</td><td>date of signing</td><td>'2016-08-15'</td>
</tr>
<tr>
  <td>product_name</td><td>varchar</td><td>type of documents being signed</td><td>'refinance'</td>
</tr>
<tr>
  <td>travel_distance</td><td>float</td><td>miles notary had to travel to signing</td><td>13.1882318</td>
</tr>
<tr>
  <td>docs_to_notary_sent</td><td>varchar</td><td>how the notary received the documents</td><td>[`emailed_to_notary', 'notary_picked_up_docs']
</tr>
</table>


# Messages

1 row per message sent to notary
For every order initiated on our platform, we will message [1,n] notaries asking if they'll accept.

<table>
<tr>
<td><b>field</b></td>
<td><b>type</b></td>
<td><b>definition</b></td>
<td><b>example</b></td></b>
</tr>
<tr>
  <td>id</td>
  <td>int</td>
  <td>unique ID for each search.  An order can have many searches.  A search can have many messages.</td>
  <td>447764</td>
</tr>
<tr>
  <td>order_id</td><td>int</td><td>foreign key to orders</td><td>549275</td>
</tr>
<tr>
  <td>notary_id</td><td>int</td><td>unique identifier for notary matched</td><td>41768</td>
</tr>
<tr>
  <td>messaged_at</td><td>timestamp</td><td>what time was the message sent</td><td>'2016-07-21 23:18'</td>
</tr>
<tr>
  <td>responded_at</td><td>timestamp</td><td>what time was a response received (if at all)</td><td>'2016-08-03 18:59'</td>
</tr>
<tr>
  <td>response</td><td>varchar</td><td>what the notary responded (if any)</td><td>'not_available'</td>
</tr>
</table>
