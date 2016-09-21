    version: 3.12.2.{build}
    pull_requests:
      do_not_increment_build_number: true
    branches:
      except:
      - coverity_scan
    platform:
    - x86
    - x64
    environment:
      BUILD_NUMBER: $(APPVEYOR_BUILD_NUMBER)
    install:
    - cmd: >-
        git submodule -q update --init --recursive
    
        $apiUrl = 'https://ci.appveyor.com/api'
        $project = Invoke-RestMethod -Method Get -Uri "$apiUrl/projects/open-eid/libdigidocpp"
        $jobId = $project.build.jobs[1].jobId
        $artifacts = Invoke-RestMethod -Method Get -Uri "$apiUrl/buildjobs/$jobId/artifacts"
        Invoke-RestMethod -Method Get -Uri "$apiUrl/buildjobs/$jobId/artifacts/$($artifacts[0].fileName)" -OutFile "libdigidocpp.msi"
        & msiexec /qn /a libdigidocpp.msi "TARGETDIR=$($pwd.Path)\libs"
    build_script:
    - ps: >-
        If ($env:Platform -Match "x86") {
          & "$env:VS120COMNTOOLS\..\..\VC\vcvarsall.bat" x86 "&&" cmake "-GNMake Makefiles" `
            "-DCMAKE_BUILD_TYPE=Release" `
            "-DOPENSSL_ROOT_DIR=C:\OpenSSL-Win32" `
            "-DQTSDK=C:\Qt\5.5\msvc2013" `
            "-DLIBDIGIDOCPP_LIBRARY=libs\libdigidocpp\x86\digidocpp.lib" `
            "-DLIBDIGIDOCPP_INCLUDE_DIR=libs\libdigidocpp\include" "&&" nmake /nologo msi
        } Else {
          $env:Path = $env:Path + ";C:\OpenSSL-Win64\bin"
          & "$env:VS120COMNTOOLS\..\..\VC\vcvarsall.bat" amd64 "&&" cmake "-GNMake Makefiles" `
            "-DCMAKE_BUILD_TYPE=Release" `
            "-DOPENSSL_ROOT_DIR=C:\OpenSSL-Win64" `
            "-DQTSDK=C:\Qt\5.5\msvc2013_64" `
            "-DLIBDIGIDOCPP_LIBRARY=libs\libdigidocpp\x64\digidocpp.lib" `
            "-DLIBDIGIDOCPP_INCLUDE_DIR=libs\libdigidocpp\include" "&&" nmake /nologo msi
        }
    artifacts:
    - path: DigiDoc3*.msi
      name: MSI