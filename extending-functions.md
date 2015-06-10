#Extending Methods

On occasion, you might have the need to extend or change the behavior of one of the methods. If you're enhancing the existing functionality, it's highly recommended that you fork the repo, and submit a [pull request](/pulls). But if your changes are custom to your project, here is the recommended approach to extending/enhancing.

    # First, move the existing function to a new location
    If(Test-Path Function:\Invoke-SomeFunction) {
        Copy Function:\Invoke-SomeFunction Function:\Invoke-SomeFunctionOriginal
    }
    
    # new function with same name as old function
    function Invoke-SomeFunction ($myNewParam, $originalParam) {
        # Do additional stuff with $myNewParam
    
        # If Required
        Invoke-SomeFunctionOld $originalParam
    }
    Export-ModuleMember Invoke-SomeFunction
    
And when you need to access it

    Import-Module ‘path\to\poshBAR’
    Import-Module ‘path\to\Invoke-SomeFunction’  # ensure its imported AFTER poshBAR
