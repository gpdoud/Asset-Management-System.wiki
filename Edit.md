         <menu-comp></menu-comp>
         <div id="firstDivAddEditList" class="MainContent form-horizontal">

	    <div class="pageTitle"><span>Edit _____</span></div>
	  
	    <div class="addEditDiv">
	    <form id="addEditForm" *ngIf="_______">
	    <div class='form-group' >

 // input forms go here

	    <div class='text-center'>
		    <button (click)='update()' id='update' class='col-md-11 col-md-offset-1 btn btn-success'>Update</button>&nbsp;
		    <button (click)='remove()' id='remove' class="col-md-11 col-md-offset-1 btn btn-danger">Delete</button>
	    </div>

	    <div class='form-group' >
		    <label class='col-md-10 col-md-offset-1 text-left'>{{message}}&nbsp;</label>
	    </div>

	    </form>	
        </div>
        </div>