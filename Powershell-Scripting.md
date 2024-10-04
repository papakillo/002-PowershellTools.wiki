PowerShell scripting is a way to automate tasks on Windows computers using a language called PowerShell. It lets you write scripts that provides instructions for the computer to follow. These scripts can help you do things like manage files, configure settings, and perform system tasks without having to click around manually. PowerShell scripts use small commands called cmdlets, which you can combine to perform more complex tasks. This makes it easier for IT professionals to handle repetitive jobs quickly and efficiently.

- [Practical Examples](Practical-Examples)
- [Basic Concepts](Basic-Concepts)

The basic useful cmdlets that form the foundation of good practice of powershell scripting   
* Lists the contents of a directory (similar to dir or ls):   
`
Get-ChildItem -Path C:\Files
`
* Changes the current directory:  
`
 Set-Location -Path C:\Files
`
* Creates a new file, folder, or other item:
`New-Item -Path "C:\Files\example.txt" -ItemType File`
* Remove an items from a directories
`
Remove-Item -Path "C:\Files\example.txt"
`

