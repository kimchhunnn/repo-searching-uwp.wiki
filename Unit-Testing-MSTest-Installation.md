Installation guide
[https://docs.microsoft.com/en-us/visualstudio/test/create-a-unit-test-project?view=vs-2019](https://docs.microsoft.com/en-us/visualstudio/test/create-a-unit-test-project?view=vs-2019)

Test Cases
- [x] Instantiate Repo
- [x] Instantiate Result
- [x] Instantiate Errors
- [x] Instantiate ErrorResponse
- [x] TestSuccessResponseHttpGetRequest
- [x] TestFailedResponseHttpGetRequest
- [x] TestValidKeywordSingleRepoSearchRepo
- [x] TestValidKeywordMultipleRepoSearchRepo
- [x] TestInvalidKeywordMultipleRepoSearchRepo
- [x] TestValidKeywordEmptyRepoSearchRepo

#### Installed with v3
Warning 1
- Severity: Warning
- Code: APPX4001
- Description: Build property AppxBundlePlatforms is not explicitly set and is calculated based on currently building architecture. Use 'Create App Package' wizard or edit project file to set it		

Warning 2
- Severity: Warning
- Code: MSB3270
- Description: There was a mismatch between the processor architecture of the project being built "MSIL" and the processor architecture of the reference "C:\Users\chhun\Documents\GitHub\repo-searching-uwp\bin\x86\Debug\repo-searching-uwp.exe", "x86". This mismatch may cause runtime failures. Please consider changing the targeted processor architecture of your project through the Configuration Manager so as to align the processor architectures between your project and references, or take a dependency on references with a processor architecture that matches the targeted processor architecture of your project.	TestProject1	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin\Microsoft.Common.CurrentVersion.targets	2202	

Error
- Severity: Error	
- Code: NU1201
- Project repo-searching-uwp is not compatible with netcoreapp3.1 (.NETCoreApp,Version=v3.1). Project repo-searching-uwp supports: uap10.0.18362 (UAP,Version=v10.0.18362)

#### Installed with v5
Warning 1
- Severity: Warning
- Code: APPX4001
- Description: Build property AppxBundlePlatforms is not explicitly set and is calculated based on currently building architecture. Use 'Create App Package' wizard or edit project file to set it		

Warning 2
- Severity: Warning
- Code: MSB3270
- Description: There was a mismatch between the processor architecture of the project being built "MSIL" and the processor architecture of the reference "C:\Users\chhun\Documents\GitHub\repo-searching-uwp\bin\x86\Debug\repo-searching-uwp.exe", "x86". This mismatch may cause runtime failures. Please consider changing the targeted processor architecture of your project through the Configuration Manager so as to align the processor architectures between your project and references, or take a dependency on references with a processor architecture that matches the targeted processor architecture of your project.	TestProject1	C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin\Microsoft.Common.CurrentVersion.targets	2202	

- Severity: Error
- Code: NU1201
- Description: Project repo-searching-uwp is not compatible with net5.0 (.NETCoreApp,Version=v5.0). Project repo-searching-uwp supports: uap10.0.18362 (UAP,Version=v10.0.18362)	TestProject2	C:\Users\chhun\Documents\GitHub\TestProject2\TestProject2.csproj	1	


How to add unit testing to existing project
[MSTest](https://docs.microsoft.com/en-us/visualstudio/test/getting-started-with-unit-testing?view=vs-2019&tabs=mstest)
