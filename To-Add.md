
http://doc.qt.io/qt-5/qstring.html#QStringLiteral
http://doc.qt.io/qt-5/qstring.html#fromWCharArray (and fromStdWString)
http://doc.qt.io/archives/qt-4.8/quuid.html
https://stackoverflow.com/questions/784929/what-is-the-not-not-operator-in-javascript
https://cmake.org/cmake/help/v3.3/command/function.html
https://stackoverflow.com/questions/32645217/visual-studio-as-an-editor-for-cmake-friendly-project
https://stackoverflow.com/questions/39027269/cmake-convert-relative-path-to-absolute-path-with-build-directory-as-current-d
https://www.electrictoolbox.com/test-file-exists-bash-shell/
https://git-scm.com/book/en/v2/Git-Branching-Rebasing
https://stackoverflow.com/questions/14500616/windows-command-prompt-log-to-a-file
https://stackoverflow.com/questions/607670/windows-shell-command-to-get-the-full-path-to-current-directory
https://stackoverflow.com/questions/16259574/c11-range-based-for-loops-evaluate-once-or-multiple-times
https://stackoverflow.com/questions/9682593/how-to-use-ifdef-with-an-or-condition
https://www.codeproject.com/Tips/479880/GetLastError-as-std-string
https://stackoverflow.com/questions/307503/whats-a-concise-way-to-check-that-environment-variables-are-set-in-a-unix-shell
http://www.cplusplus.com/forum/general/63208/
https://stackoverflow.com/questions/2067988/recursive-lambda-functions-in-c11
https://visualstudio.uservoice.com/forums/121579-visual-studio-ide/suggestions/4168312-add-debug-visualizer-for-strings-in-utf-8-encoding
https://msdn.microsoft.com/en-us/magazine/mt763237.aspx
https://stackoverflow.com/questions/4358870/convert-wstring-to-string-encoded-in-utf-8/4360247#4360247
https://stackoverflow.com/questions/46285665/combine-debug-with-release-for-c-lib-in-visual-studio
https://stackoverflow.com/questions/43526647/decltype-of-function-parameter

file(GLOB_RECURSE MY_FILES "folder/*.ext")
set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} /Zi /Od /Ob0")
set(CMAKE_EXE_LINKER_FLAGS_RELEASE "${CMAKE_EXE_LINKER_FLAGS_RELEASE} /DEBUG /OPT:REF /OPT:ICF")    

qsTr("txt")
QObject::tr("txt")
QObject::tr("%1%2").arg(x).arg(y)
QUuid::createUuid()
property Item content: Column {}

QObject::connect(sender, &Sender::mySignal, [](){});
auto connection = std::make_shared<QMetaObject::Connection>();
*connection = QObject::connect(sender, &Sender::mySignal, [this, connection]()
{
    QObject::disconnect(*connection);
});

auto length = GetShortPathNameW(longWPath.c_str(), NULL, 0);
wchar_t* buffer = new wchar_t[length];
length = GetShortPathNameW(longWPath.c_str(), buffer, length); 
if(length == 0){ /*show error*/ }
std::wstring result(buffer);
delete [] buffer;

For two arguments:
template <typename>
struct argType;
template <typename R, typename A1, typename A2>
struct argType<R(A1, A2)>
{
	using type = A2;
};
std::argType<decltype(myFn)>::type  obj;


