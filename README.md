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
- توفر حزمة `nav2_bringup` و`nav2_simple_commander` ومكتبة `PyYAML`.

---

## خطوات التشغيل

### 1. بناء مساحة العمل

```bash
cd ~/my_custom_ws
colcon build --symlink-install
2. تشغيل المحاكاة (الطرفية الأولى)
Bash
export ROS_LOCALHOST_ONLY=1
source /opt/ros/jazzy/setup.bash
source ~/my_custom_ws/install/setup.bash
ros2 launch my_robot_description slam.launch.py
3. تشغيل Nav2 مع الخريطة (الطرفية الثانية)
Bash
export ROS_LOCALHOST_ONLY=1
source /opt/ros/jazzy/setup.bash
source ~/my_custom_ws/install/setup.bash
ros2 launch nav2_bringup bringup_launch.py \
  use_sim_time:=True \
  map:=~/my_custom_ws/maps/campus_floor_1.yaml
4. تشغيل RViz2 وضبط الموقع الابتدائي (الطرفية الثالثة)
Bash
export ROS_LOCALHOST_ONLY=1
source /opt/ros/jazzy/setup.bash
source ~/my_custom_ws/install/setup.bash
rviz2 -d /opt/ros/jazzy/share/nav2_bringup/rviz/nav2_default_view.rviz \
  --ros-args -p use_sim_time:=true
بعد ظهور الخريطة في RViz2، استخدمي أداة 2D Pose Estimate لتحديد موقع الروبوت على الخريطة. سيُحفظ هذا الموقع تلقائياً كنقطة البداية التي يعود إليها الروبوت بعد انتهاء كل مهمة.
5. تشغيل عقدة الإرشاد (الطرفية الرابعة)
Bash
export ROS_LOCALHOST_ONLY=1
source /opt/ros/jazzy/setup.bash
source ~/my_custom_ws/install/setup.bash
python3 ~/my_custom_ws/guide_command_node.py
6. إدخال الوجهة المطلوبة
عند ظهور الرسالة في الطرفية، اكتبي اسم المكان واضغطي Enter:
networks lab
ai lab
embedded systems lab
neural networks lab
reading room
lecture hall 10
home للعودة الفورية إلى نقطة البداية
q لإغلاق البرنامج 
