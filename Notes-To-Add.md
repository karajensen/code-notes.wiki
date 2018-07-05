```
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

=====================================================================

http://doc.qt.io/archives/qt-4.8/quuid.html
http://doc.qt.io/qt-5/qhelpindexmodel.html
http://doc.qt.io/qt-5/qml-qtquick-parentchange.html
http://doc.qt.io/qt-5/qlocale.html
http://doc.qt.io/qt-5/qml-qtquick-transition.html
http://doc.qt.io/qt-5/qml-qtquick-gradient.html
http://doc.qt.io/qt-5/qopenglwidget.html
http://doc.qt.io/qt-5/qquickwidget.html
http://doc.qt.io/qt-5/qwidget.html
http://doc.qt.io/qt-5/qiodevice.html
http://doc.qt.io/qt-5/qdatastream.html
http://doc.qt.io/qt-5/qtextstream.html
http://doc.qt.io/qt-5/qtimer.html
http://doc.qt.io/qt-5/qdir.html
http://doc.qt.io/qt-5/qfile.html
http://doc.qt.io/qt-5/qurl.html
http://doc.qt.io/qt-5/qregexp.html
http://doc.qt.io/qt-5/qwindow.html
http://doc.qt.io/qt-5/qregularexpression.html
http://doc.qt.io/qt-5/qidentityproxymodel.html
http://doc.qt.io/qt-5/qsettings.html
http://doc.qt.io/qt-5/qqmlcomponent.html
http://doc.qt.io/qt-5/qquickpainteditem.html
http://doc.qt.io/qt-5/qml-qtquick-pinchevent.html
http://doc.qt.io/qt-5/qml-qtquick-image.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-menubaritem.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-menubar.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-groupbox.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-drawer.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-dial.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-combobox.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-checkbox.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-buttongroup.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-busyindicator.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-tumbler.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-toolseparator.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-toolbar.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-tabbutton.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-tabbar.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-switch.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-swipeview.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-stackview.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-spinbox.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-slider.html
http://doc.qt.io/qt-5/qml-qtquick-pathview.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-scrollview.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-scrollindicator.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-roundbutton.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-rangeslider.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-radiobutton.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-progressbar.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-radiodelegate.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-swipedelegate.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-checkdelegate.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-switchdelegate.html
http://doc.qt.io/qt-5/qml-qtquick-focusscope.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-frame.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-pane.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-container.html
http://doc.qt.io/qt-5/qml-qtquick-controls-splitview.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-dialogbuttonbox.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-applicationwindow.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-window-window.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-dialog.html
http://doc.qt.io/qt-5/qml-qtquick-keynavigation.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-popup.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-scrollbar.html
http://doc.qt.io/qt-5/qml-qtquick-flickable.html
https://doc.qt.io/archives/qt-5.10/qml-qtqml-models-itemselectionmodel.html
http://doc.qt.io/qt-5/qitemselectionmodel.html
http://doc.qt.io/qt-5/qqmlengine.html
http://doc.qt.io/qt-5/qquickview.html
http://doc.qt.io/qt-5/qquickwindow.html

```
