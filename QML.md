




QML颜色横向渐变（默认纵向渐变Gradient）：LinearGradient

        横向：
        Rectangle {
            gradient: Gradient {
                GradientStop {color: "#333";position: 0}
                GradientStop {color: "#222";position: 1}
            }
        }

        纵向：
        LinearGradient {
            anchors.fill: parent
            start: Qt.point(0, 0)
            end: Qt.point(300, 0)
            gradient: Gradient {
                GradientStop { position: 0.0; color: "white" }
                GradientStop { position: 1.0; color: "black" }
            }
        }


Image 让显示的图片周边变得光滑

        在做QT Quick 图片显示时常常会遇到显示的图片边缘不是平滑的（一般为原图片尺寸大于要显示的大小），呈现锯齿状，在QML书写时只需要配置mipmap属性为true就能显示漂亮的图片了







