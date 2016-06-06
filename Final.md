<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Tabner Templates</title>
<meta name="viewport"
	content="width=device-width, initial-scale=1.0, minimum-scale=1.0">
<link href="css/default.css" rel="stylesheet" type="text/css" />
<script src="js/jqueryjs.js" type="text/javascript"></script>
<script src="js/validate.min.js" type="text/javascript"></script>
<script src="js/init.js" type="text/javascript"></script>
<link rel="stylesheet" href="css/demo.css">
<link rel="stylesheet" href="css/font-awesome.css">
<link rel="stylesheet" href="css/sky-tabs.css">
<link rel="stylesheet" href="css/stylesmenu.css">

<style type="text/javascript">
$( "#collapse" ).accordion({
    collapsible: true,
    active: false
});
</style>
</head>

<body class="bg-cyan">

	<div class="body">
		<div class="navbar navbar-header">
			<div class="container-fluid">
				<img class="pull-left"
					style="max-width: 100px; margin-top: 2px; left: 0px; height: 89px;"
					src="./images/tabner.png">
			</div>
		</div>
		<!-- tabs -->
		<div
			class="sky-tabs sky-tabs-pos-left sky-tabs-anim-flip sky-tabs-response-to-icons">
			<input type="radio" name="sky-tabs" checked="" id="sky-tab1"
				class="sky-tab-content-1"> <label for="sky-tab1"><span><span><i
						class="fa fa-bolt"></i>Home</span></span></label> <input type="radio" name="sky-tabs"
				id="sky-tab2" class="sky-tab-content-2"> <label
				for="sky-tab2"><span><span><i
						class="fa fa-picture-o"></i>Employee New</span></span></label> <input type="radio"
				name="sky-tabs" id="sky-tab3" class="sky-tab-content-3"> <label
				for="sky-tab3"><span><span><i
						class="fa fa-cogs"></i>Payroll</span></span></label> <input type="radio" name="sky-tabs"
				id="sky-tab4" class="sky-tab-content-4"> <label
				for="sky-tab4"><span><span><i
						class="fa fa-globe"></i>Invoice</span></span></label>
					

			<ul>
				<li class="sky-tab-content-1">
					<div class="typography">
						<h1>Welcome!!!</h1>
						<p>
						<p class="text-right">
							<em> <a href="http://www.tabnerglobal.com/" target="_blank">Tabner
									Inc</a>.
							</em>
						</p>
					</div>
				</li>

				<li class="sky-tab-content-2">
					<div class="typography">
						<div id="accordion">
							<form id="form" class="blocks" method="POST"
												enctype="multipart/form-data" action="/templateForm">
												<h1>Basic Details</h1><br/><br/>
												<div class="container">
												<div class="collapse">
												<table id="table1" style="height:30%;">
  												<tr>	
  												<td style="width:30%;"><label>First Name:</label> </td>
												<td style="width:30%;"><label>Middle Name:</label> </td>
  												<td style="width:30%;"><label>Last Name:</label></td>
												
												</tr>
												<tr>
												<td><li class="button"><input type="text" class="text" name="firstName" placeholder="F Name" /></li></td>
												<td><li class="button"><input type="text" class="text" name="middleName" placeholder="M Name" /></li></td>
												<td><li class="button"><input type="text" class="text" name="lastName" placeholder="L Name" /></li></td>
												</tr>

												<tr>	
  												<td><label>First Name:</label> </td>
  												<td><label>Last Name:</label></td>
												
												</tr>
												<tr>
												<td><li class="button"><input type="text" class="text" name="firstName" placeholder="Name" /></li></td>
												<td><li class="button"><input type="text" class="text" name="lastName" placeholder="Name" /></li></td>
												</tr>




											<tr>
											<td>
											<p>
											<label>Middle Name:</label><li><input type="text" class="text"
												name="middleName" placeholder="Name"/></li>
										</p>
										
										<p>
											<label>Email Address:</label> <input type="text" class="text"
												name="emailAddress" placeholder="mail@xyz.com"/>
										</p>
										
										<p>
											<label>Date of Birth:</label> <input type="text" class="text"
												name="dateOfBirth" placeholder="MM/DD/YYYY" />
										</p>
										<p><label>Marital Status:</label> <input type="text"
												class="text" name="maritalStatus" placeholder="single/married"/>
										</p>
										
										<p>
											<label>SSN:</label> <input type="text" class="text"
												name="ssn" placeholder="XXX-XX-XXXX"/>
										</p>
										<p>
											<label>Contact Number:</label> <input type="text"
												class="text" name="contactNumber" placeholder="+919039020201"/>
										</p>
										<p>
											<label>Alternative Contact Number:</label> <input type="text"
												class="text" name="alternativeContactNumber" placeholder="+919030309202"/>
										</p>
										</td></tr>
										</table></div></div>
										
									<h1>Visa Details</h1>
									
									<div class="container">
									<div class="collapse">
									<table id="table2" style="width:100%; height:30%;">
  									<tr>	
  									<td>
									<p><label>Your e-mail:</label> <input type="text" class="text"
														name="emailId" placeholder="mail@xyz.com" />
												</p>
												<p>
													<label>Current Visa Status:</label> <input type="text"
														class="text" name="currentVisaStatus"
														placeholder="H1 / F1" />
												</p>
												<p>
													<label>Job Type:</label> <input type="text" class="text"
														name="jobType" placeholder="Job Type" />
												</p>
												<p>
													<label>Employee Department:</label> <input type="text"
														class="text" name="employeeDepartment"
														placeholder="Employee Dept" />
												</p>
												<p>
													<label>Employer Name:</label> <input type="text"
														class="text" name="employerName"
														placeholder="Employer Name" />
												</p>
												<p>
													<label>E-Verification Number:</label> <input type="text"
														class="text" name="eVerifyNumber"
														placeholder="E-Verification Number" />
												</p>
												<p>
													<label>EIN:</label> <input type="text" class="text"
														name="employeeIdentificationNumber"
														placeholder="39-1462426" />
												</p>
												<br/><br/>
												<p>
											<div align="right"><label>&nbsp;</label> <label>&nbsp;</label>
											<input class="btn btn-submit" type="submit" value="Submit" />
											<input class="btn btn-cancel" type="reset" value="Cancel" /></div>
									</p>
	</td></tr></table></div></div></form></div></div>
									</li>
					<li class="sky-tab-content-3">
					<div class="typography">
						<p>Have to design this form</p>
					</div>
				</li>



				<li class="sky-tab-content-4">
					<div class="typography">
						<p>Have to design this form</p>
					</div>
				</li>
			</ul>
		</div>
		<!--/ tabs -->
</div>

</body>

</html>
