## 1. **Сreation**
  - Files that describe tests should wash the following location:
    - designed to test the functionality of the kernel"\\Cardinal\Core\Testing\Tests\\**SFolder**";
    - designed to test the user's console "\\Cardinal\KMS\Tests\\**SFolder**";
    - designed to test the registry "\\Cardinal\RegistryService\Tests\\**SFolder**".

Where **SFolder** is a folder that is selected depending on what the test was created for, for example save to folder "MultiThreading" if it is tests for multithreading.

  - The file name must consist of the following parts:
    - full file path;
    - the name of the functional to be tested.
  - For tests you need to create two types of files:
    - .срр contains the body of the test
    - .h serves to call the test.
## 2. **File structure**
Тhere are also certain criteria regarding of the structure of created files:
- For **.h** files it is necessary to enter all namespaces first and already in the final namespace to call tests as the namespace placed in a namespace with tests will be ignored. However, one namespace can contain several namespaces.
- As for the structure of **.cpp** files, it looks like this: the beginning of the file should be "includes" block, at the beginning of the file you need to connect libraries and **.h** files in which tests are declared, but the main part of the file will be test bodies, written according to programming style
## 3. Test statuses
 - Four test statuses is defined:
    - **Canceled** the test did not start for one reason or another;
    - **Exception** test failed due to an unknown error;
    - **Failure (Failed)** the test failed;
    - **Success (Good)** the test was completed successful.
## 4. **Automatic testing service**
   Since testing is automated, there are services that are responsible for automatic and manual start of tests, collection and recording of test results and other functions, these are the two settings used by this service:
 - KernelServices.AutomaticTestingServiceCfg.SavedTestsCount - the number of records of test results;
 - KernelServices.AutomaticTestingServiceCfg.SelfTestingRetryTimeout - controls the interval between test runs.

Also there are several KMS commands for interaction with this service:
- storeTestsResults - manually run automatic tests and store results in file
- tests.durations - displays duration of each test runed
- tests.history - displays brief information on each test
- tests.lastRunResult - shows detailed information on the last run of the test
- tests.start - start automatic testing
- tests.stop - stop automatic testing
- tests.timer.get - get a self-test start timer
- tests.timer.set - set the self-test timer