Container related issues are found
- https://github.com/open-eid/libdigidoc/wiki/Known-issues
- https://github.com/open-eid/libdigidocpp/wiki/Known-issues

GUI:
- DigiDoc may show wrong time offset rare occasions under Windows (OSX/Linux not affected). (IB-2759)
  https://bugreports.qt.io/browse/QTBUG-35213
- Client running minimized windows will not bring newly opened document front Windows (IB-3511)
http://qt-project.org/forums/viewthread/1971
- DigiDoc Client/Crypto won't resolve folder links under windows, instead adds as files
 https://bugreports.qt-project.org/browse/QTBUG-36470
- Client/Crypto has some limitations with screen readers (MS Narrator, JAWS) when some labels or buttons are not read out correctly, functionality depends from QT - see related QT tickets https://bugreports.qt.io/issues/?jql=project+%3D+QTBUG+AND+resolution+%3D+Unresolved+AND+component+%3D+%22GUI%3A+Accessibility%22+ORDER+BY+priority+DESC and feature page http://doc.qt.io/qt-5/accessible.html . (IB-2939, IB-1691, IB-1692, IB-1705, IB-2943)
- Linux: removing file extension in file create dialog keeps file without extension (IB-3971)
- OSX: Outlook 2014, "Send container to email" functionality in DigiDoc3 Client does not work from any other folder than the Documents folder (IB-3622)
- Windows: Sending a container to email from DigiDoc, while using Outlook/Thunderbird email client, will fail if the file name contains special symbols that are not included in Windows-1252 codepage. (IB-3932; IB-3949)
- Windows: HiDPI windows are to small http://doc.qt.io/qt-5/highdpi.html (IB-3752)
- Windows 32 bit: Server access certificate is missing after upgrade if Client with some container is left open during installation and same already opened client is used to sign. Workaround is to close Client. IB-4033