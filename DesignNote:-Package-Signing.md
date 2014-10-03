_Note: design notes are point in time snapshots of thinking at any given time. They don't necessarily represent the state of the world at any point._

Package signing is the ability to sign a package as well as allowing developers to specify that a given dependency must be signed by a particular entity for package restore to work. Specifically we are talking about:
 
1.       A certificate identifier that identifies a certificate in the chain of the cert used to sign the package (SPKI)
2.       A property of the certificate, such as subject

We would allow developers to put the id in their project.json. We would not reason about the signatures at runtime, only install time when they pass from the network to the hard drive.
 
We’ve talked about a couple of different ways of signing the nupkgs but there are two ways that seem the most promising:
 
###Separate signature file
 
This is what we mostly talked about the first time we started this discussion. We would create a manifest containing hashes of the nupkg that we would sign, and leave it separate to the nupkg. With this you would download the signature file, and then use that to verify the nupkg without ever cracking it. We could possibly get hashes of the files inside the nupkg, but the nupkg itself seems easier.
 
One of the technologies we looked at for this is signed catalogue files (.cat file). The cat file is a list of files with their hashes, we can then sign the cat file. There is a tool in windows that generates a cat file from a list of files, and we can use the command line signing tools to sign the cat file once it is generated. We would probably create some tooling to combine these and make it easier, we would also need to make it work xplat. 

See: http://msdn.microsoft.com/en-us/library/aa741204(v=vs.85).aspx. 

Obviously this is just an example of one way we could do it, not the only way we could do a stand along signature.
 
The advantages of the separate signature approach is that we can verify the nupkg without cracking it, and it’s fast and easy to compute. The disadvantages are that you cannot verify a package on its own (might not be important), and you cannot modify a package once it’s created. So no editable nuspec. 
 
###Embedded signature
 
An embedded signature is still a manifest that’s signed, but it is inside the nupkg. In this case we would need to list each file we wanted to be able to verify with its associated hash. Vsix uses this approach, since they are just zip files like nupkgs are.
 
One of the interesting things about this approach is that you could choose to not sign some files in the nupkg, like the nuspec. Theoretically allowing you to edit the nuspec without invalidating the signatures of the assemblies, though I am told there are other constraints in the way of editing nuspecs. I also don’t know if this is good from a security standpoint, but it is interesting. The downside is that you need to crack the nupkg and verify each file, so it would be slower than the external file. It also allows verifying the nupkg on its own, though this may or may not be important. 
 
There is an API in the BCL that was built to sign these embedded manifests. It is designed to be used for the packages implementing the Open Packaging Conventions, which nupkg and vsix are. http://msdn.microsoft.com/en-us/library/System.IO.Packaging(v=vs.110).aspx
 
Some of the packaging apis are available on Mono, but not all of them: https://github.com/mono/mono/blob/master/mcs/class/WindowsBase/System.IO.Packaging/PackageDigitalSignatureManager.cs