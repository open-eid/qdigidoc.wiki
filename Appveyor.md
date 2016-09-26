    version: 3.12.2.{build}
    pull_requests:
      do_not_increment_build_number: true
    branches:
      except:
      - coverity_scan
    image:
    - Visual Studio 2015
    - Visual Studio 2013
    platform:
    - x86
    - x64
    environment:
      BUILD_NUMBER: $(APPVEYOR_BUILD_NUMBER)
    install:
    - ps: >-
        git submodule -q update --init --recursive

        $apiUrl = 'https://ci.appveyor.com/api'
        $project = Invoke-RestMethod -Method Get -Uri "$apiUrl/projects/open-eid/libdigidocpp"
        if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
           $jobId = $project.build.jobs[0].jobId
        } else {
           $jobId = $project.build.jobs[1].jobId
        }
        $artifacts = Invoke-RestMethod -Method Get -Uri "$apiUrl/buildjobs/$jobId/artifacts"
        Invoke-RestMethod -Method Get -Uri "$apiUrl/buildjobs/$jobId/artifacts/$($artifacts[0].fileName)" -OutFile "libdigidocpp.msi"
        & msiexec /qn /a libdigidocpp.msi "TARGETDIR=$($pwd.Path)\libs"
    build_script:
    - ps: >-
        if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
          $sdk="$env:VS140COMNTOOLS\..\..\VC\vcvarsall.bat"
          $qtsdk="C:\Qt\5.7\msvc2015"
        } Else {
          $sdk="$env:VS120COMNTOOLS\..\..\VC\vcvarsall.bat"
          $qtsdk="C:\Qt\5.7\msvc2013"
        }
        If ($env:Platform -Match "x86") {
          & $sdk x86 "&&" cmake "-GNMake Makefiles" `
            "-DCMAKE_BUILD_TYPE=Release" `
            "-DOPENSSL_ROOT_DIR=C:\OpenSSL-Win32" `
            "-DQTSDK=$qtsdk" `
            "-DLIBDIGIDOCPP_LIBRARY=libs\libdigidocpp\x86\digidocpp.lib" `
            "-DLIBDIGIDOCPP_INCLUDE_DIR=libs\libdigidocpp\include" "&&" nmake /nologo msi
        } Else {
          $env:Path = $env:Path + ";C:\OpenSSL-Win64\bin"
          & $sdk amd64 "&&" cmake "-GNMake Makefiles" `
            "-DCMAKE_BUILD_TYPE=Release" `
            "-DOPENSSL_ROOT_DIR=C:\OpenSSL-Win64" `
            "-DQTSDK=$($qtsdk)_64" `
            "-DLIBDIGIDOCPP_LIBRARY=libs\libdigidocpp\x64\digidocpp.lib" `
            "-DLIBDIGIDOCPP_INCLUDE_DIR=libs\libdigidocpp\include" "&&" nmake /nologo msi
        }
    artifacts:
    - path: DigiDoc3*.msi
      name: MSI