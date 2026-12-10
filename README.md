# مشروع روبوت الإرشاد الجامعي
## نظام التنقل الدلالي (Semantic Navigation)

عقدة تنقل تفاعلية مبنية باستخدام بيئة **ROS 2 Jazzy** وحزمة **Nav2**.
يستقبل الروبوت اسم المخبر أو القاعة من الطرفية، ويتوجه إلى الوجهة المطلوبة على الخريطة، ثم ينتظر فترة قصيرة ويعود تلقائياً إلى نقطة البداية.

---

## محتويات المشروع

- `guide_command_node.py`
  سكربت التشغيل الرئيسي لقراءة الأوامر من الطرفية، إرسال الأهداف إلى `Nav2`، تتبع نقطة البداية، والعودة التلقائية بعد الوصول.

- `config/locations.yaml`
  ملف الإحداثيات الذي يضم نقطة البداية `home` وإحداثيات المخابر والقاعات.

- `config/nav2_params.yaml`
  ملف إعدادات وضبط معاملات التنقل في `Nav2`.

- `maps/campus_floor_1.yaml` و `maps/campus_floor_1.pgm`
  ملفا الخريطة ثنائية الأبعاد للطابق الجامعي.

- `src/my_robot_description/`
  حزمة توصيف الروبوت (`URDF`)، عوالم المحاكاة في `Gazebo`، وملفات الإطلاق (`launch`).

---

## المتطلبات الأساسية

- نظام **Ubuntu** مع تثبيت **ROS 2 Jazzy**.
- توفر حزمة `nav2_simple_commander` ومكتبة `PyYAML`.
- تشغيل بيئة المحاكاة `Gazebo` مع `Nav2` و`RViz2`.

---

## خطوات التشغيل

### 1. بناء مساحة العمل وتفعيل البيئة
```bash
cd ~/my_custom_ws
colcon build --symlink-install
source install/setup.bash
2. ضبط الموقع الابتدائي في RViz2
بعد تشغيل المحاكاة وNav2 وRViz2، استخدمي أداة 2D Pose Estimate لتحديد مكان الروبوت على الخريطة.
سيُحفظ هذا الموقع تلقائياً كنقطة البداية التي يعود إليها الروبوت بعد انتهاء كل مهمة.

3. تشغيل عقدة الإرشاد
Bash
ROS_LOCALHOST_ONLY=1 && source /opt/ros/jazzy/setup.bash && source ~/my_custom_ws/install/setup.bash && python3 ~/my_custom_ws/guide_command_node.py
4. إدخال الوجهة المطلوبة
عند ظهور الرسالة في الطرفية، اكتبي اسم المكان واضغطي Enter:

networks lab

ai lab

embedded systems lab

neural networks lab

reading room

lecture hall 10

home للعودة الفورية إلى نقطة البداية

q لإغلاق البرنامج
