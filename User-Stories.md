## User Story 1 
[Cart Issue](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/issues/21)
<table>
	<tr>
		<th colspan="3">Cart
</th>
	</tr>
	<tr>
		<td>
			<strong>ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User can add and remove items to their cart.</li>
				<li>User receives a confirmation message of modifications done to his cart.</li>
				<li>User can view their cart items.</li>
			</ul>
                       <strong>NEGATIVE ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User cannot add items to their cart when clicking the "add to cart" button.</li>
				<li>User cannot remove items from their cart when clicking the "remove" button.</li>
				<li>User cannot view their cart items.</li>
			</ul>
		</td>
		<td>
			<strong>PRIORITY</strong><br>
			Medium<br><br><br><br><br>
		</td>
		<td>
			<strong>STORY POINTS</strong><br>
			6<br><br><br><br><br>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<strong>DESCRIPTION</strong><br>
			As a logged in web user,  items can be selected to go to the cart for future purchases. 
			<ul>
				<li>If you select “Remove”, the item will be removed from the cart.</li>
				<li>If you select “Add to cart”, the item will be added to the cart.</li>
			</ul>
			In all cases a confirmation message will appear explaining the modification that was done.
		</td>
	</tr>
</table>

## User Story 2
[Browsing Issue](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/issues/9)
<table>
	<tr>
		<th colspan="3">Web Browsing</th>
	</tr>
	<tr>
		<td>
			<strong>ACCEPTANCE TEST</strong><br>
			<ul>
				<li>Users are able to read all texts easily, and find the information they need.</li>
				<li>Users are easily able to find the pages and items they need.</li>
				<li>Users are able to feel familiar with a standardized appearance throughout the website.</li>
			</ul>
                       <strong>NEGATIVE ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User cannot view items available for purchase.</li>
				<li>User cannot find the page they are looking for (i.e sign up/login, etc).</li>
			</ul>
		</td>
		<td>
			<strong>PRIORITY</strong><br>
			High (Needs basic design but can be improved later)<br><br><br><br>
		</td>
		<td>
			<strong>STORY POINTS</strong><br>
			10<br><br><br><br>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<strong>DESCRIPTION</strong><br>
			Any user should be able to use the system easily, with a clear, useful and efficient UI and UX. Main points:
			<ul>
				<li>Item pages should have all the information in well placed containers.</li>
				<li>Text should be right sizes for the importance.</li>
				<li>Information should be clear and concise.</li>
				<li>All buttons and pages should be connected efficiently and logically.</li>
			</ul>
		</td>
	</tr>
</table>

<table>
	<tr>
		<th colspan="3">Risks and Countermeasures</th>
	</tr>
	<tr>
		<th colspan="2">Risks</th>
		<td>
			<li>Must ensure accuracy of inventory data, and that inventory is only updated after checkout stage, not browsing.</li>
			<li>Must ensure that an instance of the database is always live, as all items are dynamically generated (via database), and the page could display nothing in case of failure.</li>
		</td>
	</tr>
	<tr>
		<th colspan="2">Consequences</th>
		<td><li>Loss of sales and customers.</li></td>
	</tr>
	<tr>
		<th colspan="2">Countermeasures</th>
		<td><li>Perform database testing.</li></td>
	</tr>

</table>

Risk Importance: High

## User Story 3
[Authentication Issue](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/pull/46)
<table>
	<tr>
		<th colspan="3">Account Creation</th>
	</tr>
	<tr>
		<td>
			<strong>ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User is able to create an account, with an email and a password.</li>
				<li>User is able to log off and login to their account.</li>
			</ul>
                        <strong>NEGATIVE ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User cannot create an account with their information.</li>
				<li>User cannot login into their account.</li>
				<li>User cannot logoff from their account.</li>
			</ul>
		</td>
		<td>
			<strong>PRIORITY</strong><br>
			High<br><br><br>
		</td>
		<td>
			<strong>STORY POINTS</strong><br>
			21<br><br><br>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<strong>DESCRIPTION</strong><br>
			As a user, there is always the possibility of creating an account on the website. If the user already has an account he can login into his account and if the user is logged in he can log out whenever he wants.

		</td>
	</tr>
</table>

## User Story 4
[Checkout Issue](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/issues/25)
[Payment Issue](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/issues/49)
<table>
	<tr>
		<th colspan="3">Checkout and Payment</th>
	</tr>
	<tr>
		<td>
			<strong>ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User is able to register securely their payment method.</li>
                                <li>User can see the exact total amount that needs to be paid.</li>
                                <li>User can see all the information related to the order.</li>
				<li>Several payment methods may be suggested to the user and perfectly and securely implemented.</li>
			</ul>
                        <strong>NEGATIVE ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User cannot select payment methods.</li>
                                <li>User cannot see the exact total amount that needs to be paid.</li>
				<li>User cannot see all the information related to the order.</li>
				<li>User cannot enter their payment details to checkout.</li>
			</ul>
		</td>
		<td>
			<strong>PRIORITY</strong><br>
			Low (This feature must be added at the end as it cannot be implemented if the other features are still pending)<br><br><br><br>
		</td>
		<td>
			<strong>STORY POINTS</strong><br>
			7<br><br><br><br><br>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<strong>DESCRIPTION</strong><br>
			As a customer, I want to be able to checkout (buy) all the items in my cart, and get all the information associated with the 
                        order. This information includes delivery address (which I predefined in my profile), shipping information, items, total cost, 
                        order ID (confirmation).
                        As a user I want to be able to select between two payment methods (credit or debit) when checking out items
		</td>
	</tr>
</table>

## User Story 5
[Sellers Ad Issues](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/issues/52)
<table>
	<tr>
		<th colspan="3">Sellers Ad</th>
	</tr>
	<tr>
		<td>
			<strong>ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User is able to register securely their payment method.</li>
                                <li>User can see the exact total amount that needs to be paid.</li>
                                <li>User can see all the information related to the order.</li>
				<li>Several payment methods may be suggested to the user and perfectly and securely implemented.</li>
			</ul>
                        <strong>NEGATIVE ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User cannot select payment methods.</li>
                                <li>User cannot see the exact total amount that needs to be paid.</li>
				<li>User cannot see all the information related to the order.</li>
				<li>User cannot enter their payment details to checkout.</li>
			</ul>
		</td>
		<td>
			<strong>PRIORITY</strong><br>
			Low (This feature must be added at the end as it cannot be implemented if the other features are still pending)<br><br><br><br>
		</td>
		<td>
			<strong>STORY POINTS</strong><br>
			9<br><br><br><br><br>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<strong>DESCRIPTION</strong><br>
			
		</td>
	</tr>
</table>

## User Story 6
[Managing Profiles](https://github.com/Ariiiane/InGame-Emporium-soen341project2022/issues/29)
<table>
	<tr>
		<th colspan="3">Sellers Ad</th>
	</tr>
	<tr>
		<td>
			<strong>ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User is able to register securely their payment method.</li>
                                <li>User can see the exact total amount that needs to be paid.</li>
                                <li>User can see all the information related to the order.</li>
				<li>Several payment methods may be suggested to the user and perfectly and securely implemented.</li>
			</ul>
                        <strong>NEGATIVE ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User cannot select payment methods.</li>
                                <li>User cannot see the exact total amount that needs to be paid.</li>
				<li>User cannot see all the information related to the order.</li>
				<li>User cannot enter their payment details to checkout.</li>
			</ul>
		</td>
		<td>
			<strong>PRIORITY</strong><br>
			Low (This feature must be added at the end as it cannot be implemented if the other features are still pending)<br><br><br><br>
		</td>
		<td>
			<strong>STORY POINTS</strong><br>
			9<br><br><br><br><br>
		</td>
	</tr>
	<tr>
		<td colspan="3">
			<strong>DESCRIPTION</strong><br>
			
		</td>
	</tr>
</table>

