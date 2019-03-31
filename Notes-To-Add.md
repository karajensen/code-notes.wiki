```

https://wiki.qt.io/QFlags_tutorial
https://stackoverflow.com/questions/39478240/using-qts-q-declare-flags-and-q-declare-operators-for-flags-without-class-decla

namespace a
{
enum Option {
 OptionA = 1, // 000001
 OptionB = 2, // 000010
 OptionC = 4, // 000100
 OptionD = 8, // 001000
 OptionE = 16, // 010000
 OptionF = 32 // 100000
 // … some more options with value which is a power of two
 };
 Q_DECLARE_FLAGS(Options, Option)
}
Q_DECLARE_OPERATORS_FOR_FLAGS(a::Options)

a::Options options = a::OptionA | a::OptionB
options.testFlag(a::OptionA)

Q_DECLARE_FLAGS: Creates an ‘Options’ type
Q_DECLARE_OPERATORS_FOR_FLAGS: Allows operator |
Q_FLAG: Registers with variant/qml etc.
------------------------------


https://doc.qt.io/qt-5/qml-qtcharts-chartview.html
http://doc.qt.io/qt-5/qtableview.html
http://doc.qt.io/qt-5/qml-qtquick-propertyanimation.html
http://doc.qt.io/qt-5/qml-qtquick-sequentialanimation.html
http://doc.qt.io/qt-5/qtwidgets-itemviews-customsortfiltermodel-example.html
http://doc.qt.io/qt-5/qsgsimplematerialshader.html

https://doc.qt.io/qt-5/qtconcurrent.html#run
http://doc.qt.io/qt-5/thread-basics.html
http://doc.qt.io/qt-5/threads-qobject.html
http://doc.qt.io/qt-5/threads-reentrancy.html
https://doc.qt.io/qt-5/threads-technologies.html
http://doc.qt.io/qt-5/qwaitcondition.html
http://doc.qt.io/qt-5/qscreen.html
http://doc.qt.io/qt-5/quuid.html
http://doc.qt.io/qt-5/qhelpindexmodel.html
http://doc.qt.io/qt-5/qlocale.html
http://doc.qt.io/qt-5/qml-qtquick-transition.html
http://doc.qt.io/qt-5/qml-qtquick-gradient.html
http://doc.qt.io/qt-5/qopenglwidget.html
http://doc.qt.io/qt-5/qquickwidget.html
http://doc.qt.io/qt-5/qwidget.html
http://doc.qt.io/qt-5/qiodevice.html
http://doc.qt.io/qt-5/qdatastream.html
http://doc.qt.io/qt-5/qtextstream.html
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
http://doc.qt.io/qt-5/qml-qtquick-pathview.html
http://doc.qt.io/qt-5/qml-qtquick-focusscope.html
http://doc.qt.io/qt-5/qml-qtquick-controls-splitview.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-window-window.html
http://doc.qt.io/qt-5/qml-qtquick-keynavigation.html
https://doc.qt.io/archives/qt-5.10/qml-qtquick-controls2-popup.html
http://doc.qt.io/qt-5/qml-qtquick-flickable.html
https://doc.qt.io/archives/qt-5.10/qml-qtqml-models-itemselectionmodel.html
http://doc.qt.io/qt-5/qitemselectionmodel.html
http://doc.qt.io/qt-5/qqmlengine.html
http://doc.qt.io/qt-5/qquickview.html
http://doc.qt.io/qt-5/qquickwindow.html

```
