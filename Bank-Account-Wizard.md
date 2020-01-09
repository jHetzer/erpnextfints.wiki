# Introduction
The Bank Account Wizard can be used to simply creating "Bank Account" and "Bank" Doctypes.
* Currently only German banks are supported
* The customer/supplier IBAN is anonymized and sent to `https://openiban.com/validate/`
```
getBankDetailsByIBAN: function(iban,callback) {`
    const regex = /(?<=.{12})./gi;
    /*...*/
        var url = "https://openiban.com/validate/" +
            iban.replace(regex, "0") +
            "?getBIC=true&validateBankCode=true";
        $.ajax({
            url: url,
            type: 'GET',
            success: function(data){
```

# Usage
* "Create": Create a "Bank Account" and if necessary "Bank" in ERPNext for the current row
* "Create All": Start a dialog for each currently listed row one by one

![](https://user-images.githubusercontent.com/28366175/70830208-fe5b3180-1def-11ea-84cb-84c6972ea3d1.gif)
