GIAO DIEN MAN HINH SEARCH
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>AJAX based CRUD operations using jTable in Servlet and
	JSP</title>
<!-- Include one of jTable styles. -->
<link href="css/metro/crimson/jtable.css" rel="stylesheet"
	type="text/css" />
<link href="css/jquery-ui-1.10.3.custom.css" rel="stylesheet"
	type="text/css" />
<!-- Include jTable script file. -->
<script src="js/jquery-1.8.2.js" type="text/javascript"></script>
<script src="js/jquery-ui-1.10.3.custom.js" type="text/javascript"></script>
<script src="js/jquery.jtable.js" type="text/javascript"></script>
<script type="text/javascript">
	$(document).ready(function() {
		$('#PersonTableContainer').jtable({
			title : '',
			actions : {
				listAction : 'CRUDController?action=list',
				createAction : 'CRUDController?action=create',
				updateAction : 'CRUDController?action=update',
				deleteAction : 'CRUDController?action=delete'
			},
			fields : {
				userid : {
					title : 'Customer_ID',
					list : true,
					create : true
				},
				customerName : {
					title : 'Customer Name',
					width : '30%',
					edit : false
				},
				sex : {
					title : 'Sex',
					width : '10%',
					edit : true
				},
				birthDay : {
					title : 'BirthDay',
					width : '20%',
					edit : true
				},
				address : {
					title : 'Address',
					width : '40%',
					edit : true
				}
			}
		});
		$('#PersonTableContainer').jtable('load');
	});
</script>
</head>
<body bgcolor="CCFFFF">

	<div
		style="width: 60%; margin-right: 20%; margin-left: 20%; text-align: center;">
		<h1 align="left" style="color: red;">Training</h1>
		<hr>
		<div id="center">
			<h3 align="left"">Login > Search Customer</h3>
			<div id="1">
				<table align="left">
					<tr>
						<td align="left"><h4>Wellcome</h4>
						</td>
					</tr>
				</table>
			</div>
			<br> <br>
			<div
				style="width: 60%; margin-right: 20%; margin-left: 20%; text-align: center;">
				<table>
					<tr>
						<td><input type="button" value="<<">
						</td>
						<td><input type="button" value="<">
						</td>
						<td>Privous</td>

						<td>Next</td>
						<td><input type="button" value=">">
						</td>
						<td><input type="button" value=">>">
						</td>

					</tr>
				</table>
			</div>

			<div id="block-search"
				style="background-color: #F3F781; padding: 1%;">
				<table align="center">
					<tr>
						<td style="size: 10%;">Customer Name</td>
						<td><input type="text"">
						</td>
						<td style="size: 10%;">Sex:</td>
						<td><select style="">
								<option value="Male">Male</option>
								<option value="Female">Female</option>
						</select>
						</td>
						<td style="size: 10%;">BrithDay:</td>
						<td><input type="text" size="10%;">
						</td>
						<td style="padding: 1%;"></td>
						<td><input type="text" size="10%;">
						</td>
						<td><input type="button" value="Search">
						</td>

					</tr>
				</table>
			</div>
			<div id="PersonTableContainer"></div>
			<div id="block_button" style="padding: 2%;">
				<table>
					<td><input type="submit" name="actionMethod" value="Add New"><a
						href="searrch.jsp"></a>
					</td>
					<td><input type="submit" name="actionMethod" id="deletebutton"
					value="Delete" disabled="true" onclick="return checkDelete();">
					</td>
				</table>
			</div>
			<div id="footer" align="left">
				<hr>
				<label>Copy right@ 2000-2008 FUJINET, All Rights Reserved.</label>
			</div>
		</div>
		<script>
		function checkDelete() {
			return confirm("Are u sure to delete ..?");
		}
		function enableEditDelete() {
			document.getElementById('editbutton').disabled = false;
			document.getElementById('deletebutton').disabled = false;
		}
	</script>
</body>
</html>