Welcome to the OSX wiki!



/*oo        o        .o.        oooo       oo   ooo    .oooooo.          .o.       ooooooooooooo   .oooooo.   ooooooooo.   
`888b.      8       .888.       `888.     .8'   888   d8P'  `Y8b        .888.           888       d8P'  `Y8b  `888   `Y88. 
 8 `88b.    8      .8"888.       `888.   .8'    888  888               .8"888.          888      888      888  888   .d88' 
 8   `88b.  8     .8' `888.       `888. .8'     888  888              .8' `888.         888      888      888  888ooo88P'  
 8     `88b.8    .88ooo8888.       `888.8'      888  888     ooooo   .88ooo8888.        888      888      888  888`88b.    
 8       `888   .8'     `888.       `888'       888  `88.    .88'   .8'     `888.       888      `88b    d88'  888  `88b.  
o8o        `8  o88o     o8888o       `8'        888   `Y8bood8P'   o88o     o8888o     o888o      `Y8bood8P'   888o  o888*/
// osx - a browser detector -- v.2015/11  */
//osx["nOSP"]  == navigator.platform [string]
//osx["nNam"]  == navigator.name  [string]
//osx["nVer"]  == navigator.version [string]
//osx["nOSM"]  == navigator.mobile [number]
//osx["nLng"]  == navigator.language [string]
//osx["nCCE"]  == navigator.cookie enabled? [number]
//osx["nLSE"]  == navigator.local stoarge enabled? [number]
//osx["nDNT"]  == navigator.do not Track enabled? [number]
//osx["nNet"]  == navigator online or offleine? [number]
//osx["ipNum"] == navigator IP [number]
//osx["ipLng"] == navigator IP Language [string]
var osx = (function() {
    // local stuff
    // =================================================================================  get standard info
    var 
    nOSP = navigator.platform,
    nOSX = "",
    nOSV = "",
    nLng = navigator.language,
    nVer = navigator.appVersion,
    nAgt = navigator.userAgent,
    nNam = navigator.appName,
    nVer = ''+parseFloat(navigator.appVersion),
    nVem = parseInt(navigator.appVersion,10),
    nCCE = +navigator.cookieEnabled,
    nNet = window.navigator.onLine,
    nNamOffset,nVerOffset,ix,nLSE,ipNum,ipLng;

    // =================================================================================  get browsername 
    // In Opera 15+, the true version is after "OPR/" 
    if ((nVerOffset=nAgt.indexOf("OPR/"))!=-1) {
     nNam = "Opera";
     nVer = nAgt.substring(nVerOffset+4);
    }
    // In older Opera, the true version is after "Opera" or after "Version"
    else if ((nVerOffset=nAgt.indexOf("Opera"))!=-1) {
     nNam = "Opera";
     nVer = nAgt.substring(nVerOffset+6);
     if ((nVerOffset=nAgt.indexOf("Version"))!=-1) 
       nVer = nAgt.substring(nVerOffset+8);
    }
    // In MSIE, the true version is after "MSIE" in userAgent
    else if ((nVerOffset=nAgt.indexOf("MSIE"))!=-1) {
     nNam = "Microsoft Internet Explorer";
     nVer = nAgt.substring(nVerOffset+5);
    }
    // In Chrome, the true version is after "Chrome" 
    else if ((nVerOffset=nAgt.indexOf("Chrome"))!=-1) {
     nNam = "Chrome";
     nVer = nAgt.substring(nVerOffset+7);
    }
    // In Safari, the true version is after "Safari" or after "Version" 
    else if ((nVerOffset=nAgt.indexOf("Safari"))!=-1) {
     nNam = "Safari";
     nVer = nAgt.substring(nVerOffset+7);
     if ((nVerOffset=nAgt.indexOf("Version"))!=-1) 
       nVer = nAgt.substring(nVerOffset+8);
    }
    // In Firefox, the true version is after "Firefox" 
    else if ((nVerOffset=nAgt.indexOf("Firefox"))!=-1) {
     nNam = "Firefox";
     nVer = nAgt.substring(nVerOffset+8);
    }
    // In most other browsers, "name/version" is at the end of userAgent 
    else if ( (nNamOffset=nAgt.lastIndexOf(' ')+1) < 
              (nVerOffset=nAgt.lastIndexOf('/')) ) 
    {
     nNam = nAgt.substring(nNamOffset,nVerOffset);
     nVer = nAgt.substring(nVerOffset+1);
     if (nNam.toLowerCase()==nNam.toUpperCase()) {
      nNam = navigator.appName;
     }
    }
    // trim the nVer string at semicolon/space if present
    if ((ix=nVer.indexOf(";"))!=-1)
       nVer=nVer.substring(0,ix);
    if ((ix=nVer.indexOf(" "))!=-1)
       nVer=nVer.substring(0,ix);

    nVem = parseInt(''+nVer,10);
    if (isNaN(nVem)) {
     nVer  = ''+parseFloat(navigator.appVersion); 
     nVem = parseInt(navigator.appVersion,10);
    }


    // =================================================================================  get OS name 

    // mobile version
    var mobile = /Mobile|mini|Fennec|Android|iP(ad|od|hone)/.test(nVer);

    // system
    var clientStrings = [
      {s:'Windows 10', r:/(Windows 10.0|Windows NT 10.0)/},
      {s:'Windows 8.1', r:/(Windows 8.1|Windows NT 6.3)/},
      {s:'Windows 8', r:/(Windows 8|Windows NT 6.2)/},
      {s:'Windows 7', r:/(Windows 7|Windows NT 6.1)/},
      {s:'Windows Vista', r:/Windows NT 6.0/},
      {s:'Windows Server 2003', r:/Windows NT 5.2/},
      {s:'Windows XP', r:/(Windows NT 5.1|Windows XP)/},
      {s:'Windows 2000', r:/(Windows NT 5.0|Windows 2000)/},
      {s:'Windows ME', r:/(Win 9x 4.90|Windows ME)/},
      {s:'Windows 98', r:/(Windows 98|Win98)/},
      {s:'Windows 95', r:/(Windows 95|Win95|Windows_95)/},
      {s:'Windows NT 4.0', r:/(Windows NT 4.0|WinNT4.0|WinNT|Windows NT)/},
      {s:'Windows CE', r:/Windows CE/},
      {s:'Windows 3.11', r:/Win16/},
      {s:'Android', r:/Android/},
      {s:'Open BSD', r:/OpenBSD/},
      {s:'Sun OS', r:/SunOS/},
      {s:'Linux', r:/(Linux|X11)/},
      {s:'iOS', r:/(iPhone|iPad|iPod)/},
      {s:'Mac OS X', r:/Mac OS X/},
      {s:'Mac OS', r:/(MacPPC|MacIntel|Mac_PowerPC|Macintosh)/},
      {s:'QNX', r:/QNX/},
      {s:'UNIX', r:/UNIX/},
      {s:'BeOS', r:/BeOS/},
      {s:'OS/2', r:/OS\/2/},
      {s:'Search Bot', r:/(nuhk|Googlebot|Yammybot|Openbot|Slurp|MSNBot|Ask Jeeves\/Teoma|ia_archiver)/}
    ];
    for (var id in clientStrings) {
      var cs = clientStrings[id];
      if (cs.r.test(nAgt)) {
      nOSX = cs.s;
      break;
      }
    }

    // =================================================================================  get OS version 
    if (/Windows/.test(nOSX)) {
      nOSV = /Windows (.*)/.exec(nOSX)[1];
      nOSX = 'Windows';
    }
    switch (nOSX) {
      case 'Mac OS X':
        nOSV = /Mac OS X (10[\.\_\d]+)/.exec(nAgt)[1];
      break;
      case 'Android':
        nOSV = /Android ([\.\_\d]+)/.exec(nAgt)[1];
      break;
      case 'iOS':
        nOSV = /OS (\d+)_(\d+)_?(\d+)?/.exec(nAgt)[1];
      break;
    }

    var nOSPXV = nOSP+"/"+nOSX+" "+nOSV;
    
    // =================================================================================  get localStorage info 
    try {
      var storage = window.localStorage;storage.setItem("nLSE", "1");storage.removeItem("nLSE");
      var nLSE = "1";
    } catch (e) {
      var nLSE = "0";
    }

    if((nNet == true)){
      var nNet = "1";
    }else{
      var nNet = "0";
    }

    if((mobile == true)){
      var nOSM  = "1";
    }else{
      var nOSM  = "0";
    }



    var nDNT = "0"
    if((navigator.doNotTrack == "0" ) || (navigator.doNotTrack == "no" ) || (navigator.msDoNotTrack == "0" )){
      var nDNT = "0"
    }


    if((navigator.doNotTrack == "1" ) || (navigator.doNotTrack == "yes" ) || (navigator.msDoNotTrack == "1" )){
      var nDNT = "1"
    }

    var ipNum  = "0.0.0.0";
    var ipLng  = nLng;
  
    // =================================================================================  set Data /  storage or DOM 
      var 
      ipNum       = ipNum,
      ipLng       = ipLng,
      xhruiosData = "nOSP:"+nOSPXV+",nNam:"+nNam+",nVer:"+nVer+",nOSM:"+nOSM+",nLng:"+nLng+",nCCE:"+nCCE+",nLSE:"+nLSE+",nDNT:"+nDNT+",nNet:"+nNet+",ipNum:"+ipNum+",ipLng:"+ipLng;
      console.log("xhruiosData == "+ xhruiosData);
      if((nCCE == "0") && (nLSE == "0")){
       document.body.setAttribute("data-xhr-uxosx",xhruiosData);
      }else if((nCCE == "1") && (nLSE == "0")){
       document.body.setAttribute("data-xhr-uxosx",xhruiosData);
      }else if((nCCE == "1") && (nLSE == "1")){
       document.body.setAttribute("data-xhr-uxosx",xhruiosData);
      }

    // stuff visible in namespace object
    return {
        nOSP  : nOSPXV,
        nNam  : nNam,
        nVer  : nVer,
        nOSM  : nOSM,
        nLng  : nLng,
        nCCE  : nCCE,
        nLSE  : nLSE,
        nDNT  : nDNT,
        nNet  : nNet,
        ipNum : ipNum,
        ipLng : ipLng
    };
})();
