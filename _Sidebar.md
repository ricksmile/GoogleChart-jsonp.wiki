#ajax物件
code:
> 
`function AJAX(url, data, fun) {`
    `$.ajax({`
            `url: url,
            type: 'GET',
            data: data,
            timeout: 180000,
            //async: false,//tmp
            error: function(xhr, ajaxOptions, thrownError) {
                //alert(xhr.status);
                //alert(thrownError);
            },
            success: function(response) {
                fun(response);
            }
        }); //$.ajax
} // end function AJAX`

用法:
> 
`var url = 'http://data.thicloud.org/api/action/datastore/search.json';//-A
        var fun = function (response) {
           getGeoData(response);//-B
        };
        var pa = {
            resource_id: Resource_id//-C
        };
        AJAX(url, pa, fun);`

解釋:
> 
//-A : 相同網域網址
> 
//-B : 回呼函式名稱,respons 回傳參數
> 
//-B : 傳遞參數
> 