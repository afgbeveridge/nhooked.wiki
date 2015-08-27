# Simple test #1 - powershell
There is a powershell script (simulator.ps1) that:
* Starts an NHooked engine, using the entity framework integration and resource limited message handling
* Starts a pseudo remote HTTP client (localhost:8080)
* Invokes the NHookedSimulator, which randomly sends messages targeting different subscriptions

To run this script, you will need to have an accessible version of SQL Server running. If you wish to change the connection string (which defaults to `Data Source=.\sqlexpress;Initial Catalog=NHooked;Integrated Security=SSPI;MultipleActiveResultSets=True;`), edit the app.config file in NHookedExamples and rebuild.

If you have a restricted powershell policy in place, the easiest way to execute the script is to:
* Open a CMD window as the administrator
* cd to <base directory>\nhooked\src\Hooked
* Type powershell <ENTER>
* Then:
* type simulator.ps1 | PowerShell.exe -noprofile -

Two windows will open quickly enough, and then a third will open after about 10 seconds which will start generating messages. You should see them appearing in the initial two windows.

# Simple test #2 - manual
A very simple test example is supplied that demonstrates the round trip operation of nhooked.

To execute:
* Open and build the solution
* Open a command prompt, and navigate to (under your clone) nhooked\src\Hooked\NHookedExamples\bin\Debug
* Type Hooked <ENTER>
* The simple nhooked example is now running, awaiting a message to process

For my testing, I then open the advanced REST client in Chrome (see the Chrome store), and enter:
* URL: http://localhost:55555
* Http verb: POST
* A raw payload of:
{ 
 "TopicName": "Test",
 "ChannelMonicker": "Client",
 "Sequence" : "0",
 "WhenCreated": "2015-08-11 09:34:01",
 "Body": { 
     "Id": 72,
     "Action": "Update",
     "Success": true
  }
}
* Optionally change the content type of the request
* Press Send

All being well, the console window should show a handler being activated, and a message dumped as well. The REST client should have an HTTP response status of 200, 
and a JSON response body of { "accepted": true }