# Introduction
The Bank Account Wizard can be used to simply creating "Bank Account" and "Bank" Doctypes.
* Currently only German banks are supported
* The customer/supplier IBAN is anonymized and sent to `https://openiban.com/v2/calculate/`
```
getBankDetailsByIBAN: function(iban,callback) {`
    var url = "https://openiban.com/v2/calculate/" +`
      iban.substring(0, 2) + "/" +`
      iban.substring(4, 12) + "/" +`
      "9999999999"`
    $.ajax({
        url: url,
        type: 'GET',
        success: function(data){
```

# Usage
* "Create": Create a "Bank Account" and if necessary "Bank" in ERPNext for the current row
* "Create All": Start a dialog for each currently listed row one by one

![](https://user-images.githubusercontent.com/28366175/70830208-fe5b3180-1def-11ea-84cb-84c6972ea3d1.gif)
