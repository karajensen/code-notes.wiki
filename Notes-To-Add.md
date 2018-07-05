```
http://doc.qt.io/archives/qt-4.8/quuid.html
https://cmake.org/cmake/help/v3.3/command/function.html
https://stackoverflow.com/questions/32645217/visual-studio-as-an-editor-for-cmake-friendly-project
https://stackoverflow.com/questions/39027269/cmake-convert-relative-path-to-absolute-path-with-build-directory-as-current-d
https://www.electrictoolbox.com/test-file-exists-bash-shell/
https://git-scm.com/book/en/v2/Git-Branching-Rebasing
https://stackoverflow.com/questions/14500616/windows-command-prompt-log-to-a-file
https://stackoverflow.com/questions/607670/windows-shell-command-to-get-the-full-path-to-current-directory
https://stackoverflow.com/questions/16259574/c11-range-based-for-loops-evaluate-once-or-multiple-times
https://stackoverflow.com/questions/9682593/how-to-use-ifdef-with-an-or-condition
https://stackoverflow.com/questions/307503/whats-a-concise-way-to-check-that-environment-variables-are-set-in-a-unix-shell
http://www.cplusplus.com/forum/general/63208/
https://stackoverflow.com/questions/2067988/recursive-lambda-functions-in-c11
https://visualstudio.uservoice.com/forums/121579-visual-studio-ide/suggestions/4168312-add-debug-visualizer-for-strings-in-utf-8-encoding
https://msdn.microsoft.com/en-us/magazine/mt763237.aspx
https://stackoverflow.com/questions/4358870/convert-wstring-to-string-encoded-in-utf-8/4360247#4360247
https://stackoverflow.com/questions/46285665/combine-debug-with-release-for-c-lib-in-visual-studio
https://stackoverflow.com/questions/43526647/decltype-of-function-parameter
http://doc.qt.io/qt-5/qtalgorithms.html
http://doc.qt.io/qt-5/qml-qtquick-parentchange.html
http://doc.qt.io/qt-5/qlocale.html
http://doc.qt.io/qt-5/qtmath.html
http://doc.qt.io/qt-5/qtglobal.html
https://doc.qt.io/qt-5/threads-qobject.html#signals-and-slots-across-threads
https://stackoverflow.com/questions/46111872/qicon-with-svg-appears-black

std::for_each( A.rbegin(), A.rend(), [](int i) { /*code*/ } );

View Hidden Files on Mac:
defaults write com.apple.finder AppleShowAllFiles -bool true
killall Finder

Supported containers in QML
Certain C++ sequence types are supported transparently in QML as JavaScript Array types.In particular, QML currently supports:
QList<int>
QList<qreal>
QList<bool>
QList<QString> and QStringList
QVector<QString>
std::vector<QString>
QList<QUrl>
QVector<QUrl>
std::vector<QUrl>
QVector<int>
QVector<qreal>
QVector<bool>
std::vector<int>
std::vector<qreal>
std::vector<bool>
Other basic types need QList<QVariant>, custom types need QList<QObject*>

Invoking a method from a QObject*
auto metaObject = myObj->metaObject();
auto methodIndex = metaObject->indexOfMethod("myFn(QVariant,bool)");
if (methodIndex != -1)
{
    QMetaMethod method = metaObject->method(methodIndex);
    if(method.isValid())
    {
        QVariant variant;
        if (method.invoke(myObj, 
            Q_RETURN_ARG(QVariant, variant), 
            Q_ARG(QVariant, QVariant::fromValue(true)), 
            Q_ARG(bool, false)))
        {
            return variant.value<bool>();
        }
    }
}

qsTr("txt")
QObject::tr("txt")
QObject::tr("%1%2").arg(x).arg(y)
QUuid::createUuid()

For two arguments:
template <typename>
struct argType;
template <typename R, typename A1, typename A2>
struct argType<R(A1, A2)>
{
	using type = A2;
};
std::argType<decltype(myFn)>::type  obj;

```
