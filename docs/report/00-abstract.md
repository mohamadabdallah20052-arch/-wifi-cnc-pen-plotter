# Abstract

This project presents the design and implementation of a low-cost, two-axis CNC pen plotter that is controlled wirelessly from a mobile phone without a computer, an installed application or an Internet connection. The system is built around a PIC16F876A microcontroller, which acts as the motion controller, and a Wemos D1 Mini (ESP8266) module, which acts as a Wi-Fi access point and web server. The two boards communicate over a UART link at [TODO: baud rate] baud.

The PIC firmware receives G-code line by line, parses it using fixed-point arithmetic, and generates coordinated motion on the X and Y axes with the Bresenham line algorithm. Two A4988 drivers power the stepper motors from a 12 V supply, while an SG90 servo, driven by a PWM signal from the CCP1 module and Timer1, lifts and lowers the pen. The firmware supports homing with limit switches, a START/PAUSE button, an emergency stop, and a 16x2 LCD connected over I2C through a PCF8574 expander. Flow control is achieved by replying "ok" after each executed line.

The web page served by the Wemos lets the user type text, which is converted to G-code with a single-stroke font, convert an image to G-code in outline or shading mode, jog the axes manually, paste G-code directly, and follow the machine status live. The system was first verified in Proteus 8.7 and in a browser-based simulator that runs the real compiled firmware, and was then built on a hand-made PCB and tested on real hardware. In the tests, [TODO: measured result, e.g. a 100 mm line was drawn with an error of X mm], and [TODO: second measured result, e.g. drawing time compared with the estimate]. The total cost of the prototype was about [TODO: total cost] USD.

**Keywords:** CNC pen plotter, PIC16F876A, ESP8266, A4988, G-code, stepper motor, Wi-Fi.

---

# الملخص

يعرض هذا المشروع تصميم وتنفيذ راسمة قلم CNC ثنائية المحاور منخفضة التكلفة، يتم التحكم بها لاسلكيًا من الهاتف المحمول دون الحاجة إلى حاسوب أو تثبيت تطبيق أو اتصال بالإنترنت. يعتمد النظام على متحكم دقيق PIC16F876A يتولى التحكم بالحركة، وعلى وحدة Wemos D1 Mini (ESP8266) تعمل كنقطة وصول Wi-Fi وخادم ويب، ويتواصل اللوحان عبر وصلة UART بسرعة [TODO: baud rate] baud.

يستقبل البرنامج الثابت للمتحكم PIC أوامر G-code سطرًا بسطر، ويحللها باستخدام حساب الفاصلة الثابتة، ثم يولد حركة منسقة على المحورين X وY باستخدام خوارزمية Bresenham لرسم الخطوط. يغذي مشغلان من نوع A4988 المحركين الخطويين من مصدر 12 V، بينما يرفع محرك سيرفو SG90 القلم ويخفضه بإشارة PWM مولدة من الوحدة CCP1 والمؤقت Timer1. يدعم البرنامج العودة إلى نقطة الأصل باستخدام مفاتيح النهاية، وزر START/PAUSE، وزر إيقاف طارئ، وشاشة LCD بحجم 16x2 موصولة عبر I2C بواسطة الموسع PCF8574. ويتم التحكم بتدفق البيانات بإرسال الرد "ok" بعد تنفيذ كل سطر.

تتيح صفحة الويب المستضافة على Wemos للمستخدم كتابة نص يُحوَّل إلى G-code بخط أحادي الخط، وتحويل صورة إلى G-code بنمط الحدود أو التظليل، وتحريك المحاور يدويًا، ولصق G-code مباشرة، ومتابعة حالة الآلة مباشرة. تم التحقق من النظام أولًا باستخدام برنامج Proteus 8.7 ومحاكٍ يعمل في المتصفح ويشغّل البرنامج الثابت الحقيقي، ثم بُني على لوحة دارة مطبوعة مصنوعة يدويًا واختُبر على العتاد الحقيقي. وقد أظهرت الاختبارات أن [TODO: النتيجة المقاسة]، وأن [TODO: النتيجة المقاسة الثانية]. وبلغت التكلفة الإجمالية للنموذج حوالي [TODO: التكلفة] دولار أمريكي.

**الكلمات المفتاحية:** راسمة قلم CNC، PIC16F876A، ESP8266، A4988، G-code، محرك خطوي، Wi-Fi.
