
function addrow2() {
  
    document.getElementById("message-text3").innerHTML =  document.getElementById("h").innerHTML;
    document.getElementById("message-text5").innerHTML =  document.getElementById("dlrnm").innerHTML;
  
  var x = document.getElementById("message-text4").value;
  var y = document.getElementById("message-text3").value;
 
  
  var formData = {
    Activity_Log: x,
    Log_Id: y,
 
  };
  
  var config = {
    formName: "Activity_log1",
    data: {
      data: formData,
    },
  };
  ZOHO.CREATOR.API.addRecord(config).then(function (response) {
    console.log("Record add successfully");
    document.getElementById("message-text4").value = "";
  });
  }