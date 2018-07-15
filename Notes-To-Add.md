```
https://cmake.org/cmake/help/v3.3/command/function.html
https://git-scm.com/book/en/v2/Git-Branching-Rebasing
https://stackoverflow.com/questions/307503/whats-a-concise-way-to-check-that-environment-variables-are-set-in-a-unix-shell
https://stackoverflow.com/questions/2067988/recursive-lambda-functions-in-c11
https://msdn.microsoft.com/en-us/magazine/mt763237.aspx
https://stackoverflow.com/questions/43526647/decltype-of-function-parameter

https://woboq.com/blog/how-qt-signals-slots-work.html
https://woboq.com/blog/how-qt-signals-slots-work-part2-qt5.html
https://doc.qt.io/qt-5/threads-qobject.html#signals-and-slots-across-threads
http://doc.qt.io/qt-5/thread-basics.html
http://doc.qt.io/qt-5/threads-qobject.html
http://doc.qt.io/qt-5/threads-reentrancy.html
https://doc.qt.io/qt-5/threads-technologies.html

For two arguments:
template <typename>
struct argType;
template <typename R, typename A1, typename A2>
struct argType<R(A1, A2)>
{
	using type = A2;
};
std::argType<decltype(myFn)>::type  obj;

https://stackoverflow.com/questions/45652525/qml-filling-menu-with-model-items
https://stackoverflow.com/questions/9264750/qt-signals-and-slots-object-disconnect
http://doc.qt.io/qt-5/signalsandslots.html#signals-and-slots-with-default-arguments
https://stackoverflow.com/questions/32124715/is-it-possible-to-disconnect-all-of-a-qobjects-connections-without-deleting-it (Metaobject::Connection requires disconnect)
https://stackoverflow.com/questions/1246933/order-of-slots-called-on-qobject
http://doc.qt.io/qt-5/qtglobal.html#qOverload

QT_FORWARD_DECLARE_CLASS(QQuickItem)

    // Cannot use qOverload for Windows: https://bugreports.qt.io/browse/QTBUG-61667
    void(MyClass1::*signal)(int) = &MyClass1::mySignal;
    void(MyClass2::*slot)(int) = &MyClass2::mySlot;
    QObject::connect(obj1, signal, obj2, slot);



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
