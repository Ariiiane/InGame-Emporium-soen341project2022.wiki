## User Story 1
<table>
	<tr>
		<th colspan="3">Cart</th>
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
				<li>User can add and remove items to their cart.</li>
				<li>User receives a confirmation message of modifications done to his cart.</li>
				<li>User can view their cart items.</li>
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
				<li>User can add and remove items to their cart.</li>
				<li>User receives a confirmation message of modifications done to his cart.</li>
				<li>User can view their cart items.</li>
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

## User Story 3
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
				<li>User can add and remove items to their cart.</li>
				<li>User receives a confirmation message of modifications done to his cart.</li>
				<li>User can view their cart items.</li>
			</ul>
		</td>
		<td>
			<strong>PRIORITY</strong><br>
			High<br><br><br>
		</td>
		<td>
			<strong>STORY POINTS</strong><br>
			4<br><br><br>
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
<table>
	<tr>
		<th colspan="3">Checkout and Payment</th>
	</tr>
	<tr>
		<td>
			<strong>ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User is able to register securely their payment method.</li>
				<li>User pay securely the exact total amount.</li>
				<li>Several payment methods may be suggested to the user and perfectly and securely implemented.</li>
			</ul>
                        <strong>NEGATIVE ACCEPTANCE TEST</strong><br>
			<ul>
				<li>User can add and remove items to their cart.</li>
				<li>User receives a confirmation message of modifications done to his cart.</li>
				<li>User can view their cart items.</li>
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
			As a user, a payment method must be available. Also, the payment information of the user must be securely saved in the database, with no possible way of leakage as these are really sensitive data. Finally, the exact amount (subtotal, with taxes, shipping and miscellaneous fees, discounts if applicable)  must be deducted from the user’s payment method; nothing more , nothing less. 
		</td>
	</tr>
</table>
