```

- OffscreenWindow/Renderer
- Ripple
- DraggableItem
- QmlMisc + Add qml/c++ singletons to example project

https://stackoverflow.com/questions/30829364/open-utf8-encoded-filename-in-c-windows
https://en.cppreference.com/w/cpp/types/decay
https://doc.qt.io/qt-5.9/qtquickcontrols2-customize.html#customizing-combobox
http://doc.qt.io/archives/qt-4.8/qwaitcondition.html
http://doc.qt.io/qt-5/qtqml-cppintegration-data.html#qvariantlist-and-qvariantmap-to-javascript-array-and-object
https://doc.qt.io/qt-5.11/qtconcurrent.html#run
http://doc.qt.io/qt-5/qscreen.html
http://doc.qt.io/qt-5/qtquick-tutorials-dynamicview-dynamicview3-example.html
http://doc.qt.io/qt-5/qml-qtqml-models-delegatemodel.html

Text:
// When using RichText, linkColor cannot be used.
textFormat: Text.RichText
text: "<style>a:link { color: " + Theme.textLinkColor + "; }</style>" + myText

Scrollview:
Set contentWidth: -1 to prevent flicking horizontally, use interactive:false for flickables

ListView:
Layout.preferredHeight: contentHeight

dynamicPropertyNames for QObject not sent to QML
http://doc.qt.io/qt-5/qqmlpropertymap.html
https://machinekoder.com/creating-qml-properties-dynamically-runtime-c/
https://stackoverflow.com/questions/20293838/qml-list-all-object-members-properties-in-console

Git reset --hard origin/remote_branch    To reset branch to what is on remote_branch, commits are lost after
https://stackoverflow.com/questions/1628088/reset-local-repository-branch-to-be-just-like-remote-repository-head

https://www.cprogramming.com/tutorial/printf-format-strings.html
For integers, on the other hand, the precision it controls the minimum number of digits printed:
printf( "%.3d", 10 );
Will print the number 10 with three digits:
010

ComboBox:
text: control.textRole ? (Array.isArray(control.model) ? modelData[control.textRole] : model[control.textRole]) : modelData





http://mayaposch.wordpress.com/2011/11/01/how-to-really-truly-use-qthreads-the-full-explanation/
https://woboq.com/blog/how-qt-signals-slots-work-part3-queuedconnection.html
https://doc.qt.io/qt-5/threads-qobject.html#signals-and-slots-across-threads
http://doc.qt.io/qt-5/thread-basics.html
http://doc.qt.io/qt-5/threads-qobject.html
http://doc.qt.io/qt-5/threads-reentrancy.html
https://doc.qt.io/qt-5/threads-technologies.html
http://doc.qt.io/qt-5/qwaitcondition.html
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
http://doc.qt.io/qt-5/qml-qtquick-flickable.html
https://doc.qt.io/archives/qt-5.10/qml-qtqml-models-itemselectionmodel.html
http://doc.qt.io/qt-5/qitemselectionmodel.html
http://doc.qt.io/qt-5/qqmlengine.html
http://doc.qt.io/qt-5/qquickview.html
http://doc.qt.io/qt-5/qquickwindow.html

```
