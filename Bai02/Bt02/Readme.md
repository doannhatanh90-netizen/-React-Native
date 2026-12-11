- **Tên bài nộp:** `LearningApp`
- **Link Expo:** https://snack.expo.dev/@doanmainhatanh/-learningapp

---

## 2. Các dòng code và sự thay đổi giao diện của các component

### `App.js`
```javascript
<View style="{styles.screen}">
  <Header greeting="{studentInfo.greeting}" major="{studentInfo.major}" name="{studentInfo.name}" studentId="{studentInfo.studentId}"/>
  <ScrollView contentContainerStyle="{styles.content}">
    <Text style="{styles.sectionTitle}">Thống kê khóa học</Text>
    <View style="{styles.statsRow}">
      {stats.map((item) => (
        <StatCard accentColor="{item.accentColor}" key="{item.id}" label="{item.label}" value="{item.value}"/>
      ))}
    </View>
    <Text style="{styles.sectionTitle}">Danh sách môn học</Text>
    {courses.map((course) => (
      <CourseCard instructor="{course.instructor}" key="{course.id}" progress="{course.progress}" status="{course.status}" title="{course.title}"/>
    ))}
  </ScrollView>
  <BottomMenu activeTab="{activeTab}" onSelectTab="{setActiveTab}"/>
</View>
