link bai tap

https://snack.expo.dev/@doanmainhatanh/bookingapp

**App.js:**

- Là tập tin chính, chịu trách nhiệm khởi tạo và quản lý toàn bộ ứng dụng BookingApp.
- Import các màn hình và thư viện React Navigation.
- Sử dụng NavigationContainer để quản lý hệ thống điều hướng.
- Sử dụng createNativeStackNavigator để tạo Stack Navigation.
- Đăng ký bốn màn hình: HomeScreen, ServiceDetailScreen, BookingScreen và ConfirmationScreen.
- Thiết lập màu nền, màu tiêu đề và phong cách thanh điều hướng thống nhất cho ứng dụng.
- Hỗ trợ chuyển đổi, truyền tham số và quay lại giữa các màn hình trong quá trình đặt lịch.

```
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

import HomeScreen from './screens/HomeScreen';
import ServiceDetailScreen from './screens/ServiceDetailScreen';
import BookingScreen from './screens/BookingScreen';
import ConfirmationScreen from './screens/ConfirmationScreen';

const Stack = createNativeStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator
        screenOptions={{
          headerStyle: {
            backgroundColor: '#30241E',
          },
          headerTintColor: '#FFFFFF',
          headerTitleAlign: 'center',
          headerTitleStyle: {
            fontWeight: 'bold',
          },
          contentStyle: {
            backgroundColor: '#F8F3EB',
          },
        }}
      >
        <Stack.Screen
          name="Home"
          component={HomeScreen}
          options={{ title: 'LUXE SPA' }}
        />

        <Stack.Screen
          name="ServiceDetail"
          component={ServiceDetailScreen}
          options={{ title: 'Chi tiết dịch vụ' }}
        />

        <Stack.Screen
          name="Booking"
          component={BookingScreen}
          options={{ title: 'Đặt lịch hẹn' }}
        />

        <Stack.Screen
          name="Confirmation"
          component={ConfirmationScreen}
          options={{ title: 'Xác nhận đặt lịch' }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

**HomeScreen:** 

Hiển thị banner quảng cáo và danh sách dịch vụ spa, bao gồm hình ảnh, tên dịch vụ, thời lượng và giá tiền. Cho phép người dùng lựa chọn dịch vụ.

```
import React from 'react';
import {
  View,
  Text,
  ImageBackground,
  ScrollView,
  StyleSheet,
} from 'react-native';

import ServiceCard from '../components/ServiceCard';

const services = [
  {
    id: 1,
    name: 'Massage thư giãn',
    duration: 60,
    price: 450000,
    image: 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?w=900',
    description:
      'Liệu trình massage toàn thân giúp thư giãn cơ thể, giảm căng thẳng và phục hồi năng lượng.',
  },
  {
    id: 2,
    name: 'Chăm sóc da mặt',
    duration: 45,
    price: 350000,
    image: 'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?w=900',
    description:
      'Làm sạch sâu, cấp ẩm và chăm sóc làn da bằng quy trình chuyên nghiệp.',
  },
  {
    id: 3,
    name: 'Gội đầu dưỡng sinh',
    duration: 50,
    price: 250000,
    image: 'https://images.unsplash.com/photo-1562322140-8baeececf3df?w=900',
    description:
      'Kết hợp chăm sóc tóc và massage da đầu mang lại cảm giác thư thái.',
  },
  {
    id: 4,
    name: 'Chăm sóc móng',
    duration: 40,
    price: 200000,
    image: 'https://images.unsplash.com/photo-1604654894610-df63bc536371?w=900',
    description:
      'Chăm sóc móng tay, tạo kiểu và làm đẹp với phong cách tinh tế.',
  },
  {
    id: 5,
    name: 'Liệu trình spa cao cấp',
    duration: 90,
    price: 850000,
    image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?w=900',
    description:
      'Trải nghiệm chăm sóc toàn diện trong không gian sang trọng và yên tĩnh.',
  },
];

export default function HomeScreen({ navigation }) {
  return (
    <ScrollView
      style={styles.container}
      showsVerticalScrollIndicator={false}
    >
      <ImageBackground
        source={{
          uri: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?w=1200',
        }}
        style={styles.banner}
        imageStyle={{ borderRadius: 22 }}
      >
        <View style={styles.overlay}>
          <Text style={styles.brand}>LUXE SPA</Text>

          <Text style={styles.bannerTitle}>
            Đánh thức vẻ đẹp của bạn
          </Text>

          <Text style={styles.bannerText}>
            Tận hưởng từng phút giây thư giãn
          </Text>
        </View>
      </ImageBackground>

      <Text style={styles.title}>
        Dịch vụ nổi bật
      </Text>

      <Text style={styles.subtitle}>
        Lựa chọn dịch vụ phù hợp với bạn
      </Text>

      {services.map((service) => (
        <ServiceCard
          key={service.id}
          service={service}
          onPress={() =>
            navigation.navigate('ServiceDetail', {
              service,
            })
          }
        />
      ))}

      <Text style={styles.footer}>
        BookingApp • Đặt lịch trực tuyến
      </Text>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
    backgroundColor: '#F8F3EB',
  },
  banner: {
    height: 240,
    marginBottom: 25,
    justifyContent: 'flex-end',
  },
  overlay: {
    backgroundColor: 'rgba(30,20,15,0.55)',
    borderRadius: 22,
    padding: 22,
    flex: 1,
    justifyContent: 'flex-end',
  },
  brand: {
    color: '#E8C887',
    fontSize: 16,
    letterSpacing: 5,
    fontWeight: 'bold',
  },
  bannerTitle: {
    color: '#FFFFFF',
    fontSize: 30,
    fontWeight: 'bold',
    marginVertical: 12,
  },
  bannerText: {
    color: '#F5E8D7',
    fontSize: 15,
  },
  title: {
    fontSize: 27,
    fontWeight: 'bold',
    color: '#30241E',
  },
  subtitle: {
    color: '#817269',
    fontSize: 15,
    marginTop: 6,
    marginBottom: 20,
  },
  footer: {
    textAlign: 'center',
    color: '#817269',
    paddingBottom: 35,
  },
});
```

**ServiceDetailScreen:** 

Hiển thị thông tin chi tiết, mô tả, giá tiền và quyền lợi của dịch vụ. Cho phép chuyển sang màn hình đặt lịch.

```
import React from 'react';
import {
  View,
  Text,
  Image,
  Pressable,
  StyleSheet,
} from 'react-native';

export default function ServiceCard({ service, onPress }) {
  return (
    <Pressable
      onPress={onPress}
      style={({ pressed }) => [
        styles.card,
        { opacity: pressed ? 0.75 : 1 },
      ]}
    >
      <Image
        source={{ uri: service.image }}
        style={styles.image}
      />

      <View style={styles.content}>
        <Text style={styles.name}>{service.name}</Text>

        <Text style={styles.duration}>
          Thời lượng: {service.duration} phút
        </Text>

        <Text style={styles.price}>
          {service.price.toLocaleString('vi-VN')} đ
        </Text>

        <View style={styles.button}>
          <Text style={styles.buttonText}>
            Xem chi tiết →
          </Text>
        </View>
      </View>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#FFFFFF',
    borderRadius: 20,
    overflow: 'hidden',
    marginBottom: 20,
    elevation: 4,
    shadowColor: '#000',
    shadowOpacity: 0.1,
    shadowRadius: 8,
    shadowOffset: { width: 0, height: 3 },
  },
  image: {
    width: '100%',
    height: 190,
  },
  content: {
    padding: 18,
  },
  name: {
    fontSize: 22,
    fontWeight: 'bold',
    color: '#30241E',
  },
  duration: {
    fontSize: 15,
    color: '#817269',
    marginTop: 8,
  },
  price: {
    fontSize: 22,
    color: '#A67C36',
    fontWeight: 'bold',
    marginTop: 10,
  },
  button: {
    backgroundColor: '#30241E',
    padding: 14,
    borderRadius: 12,
    marginTop: 14,
    alignItems: 'center',
  },
  buttonText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 16,
  },
});
```

**BookingScreen:** 

Cho phép khách hàng nhập họ tên, lựa chọn ngày, giờ hẹn, kiểm tra thông tin và thay đổi lịch hẹn trước khi xác nhận.

```
import React, { useState } from 'react';
import {
  View,
  Text,
  TextInput,
  Pressable,
  ScrollView,
  Alert,
  StyleSheet,
} from 'react-native';

import DateSelector from '../components/DateSelector';
import TimeSlot from '../components/TimeSlot';
import BookingSummary from '../components/BookingSummary';

const times = [
  '08:00', '09:00', '10:00',
  '11:00', '13:00', '14:00',
  '15:00', '16:00', '17:00',
];

export default function BookingScreen({
  route,
  navigation,
}) {
  const { service } = route.params;

  const [customer, setCustomer] = useState('');
  const [date, setDate] = useState('');
  const [time, setTime] = useState('');
  const [review, setReview] = useState(false);

  const handleReview = () => {
    if (!customer.trim()) {
      Alert.alert(
        'Thông báo',
        'Vui lòng nhập tên khách hàng.'
      );
      return;
    }

    if (!date || !time) {
      Alert.alert(
        'Thông báo',
        'Vui lòng chọn đầy đủ ngày và giờ hẹn.'
      );
      return;
    }

    setReview(true);
  };

  const handleConfirm = () => {
    navigation.navigate('Confirmation', {
      service,
      customer: customer.trim(),
      date,
      time,
    });
  };

  return (
    <ScrollView
      style={styles.container}
      keyboardShouldPersistTaps="handled"
    >
      <View style={styles.header}>
        <Text style={styles.headerTitle}>
          {review ? 'Kiểm tra lịch hẹn' : 'Đặt lịch của bạn'}
        </Text>

        <Text style={styles.headerText}>
          {service.name}
        </Text>
      </View>

      {!review ? (
        <>
          <Text style={styles.title}>
            Tên khách hàng
          </Text>

          <TextInput
            style={styles.input}
            placeholder="Nhập họ và tên"
            placeholderTextColor="#A69A90"
            value={customer}
            onChangeText={setCustomer}
          />

          <DateSelector
            selectedDate={date}
            onSelect={setDate}
          />

          <Text style={styles.title}>
            Chọn giờ hẹn
          </Text>

          <View style={styles.times}>
            {times.map((item) => (
              <TimeSlot
                key={item}
                time={item}
                selected={time === item}
                onPress={() => setTime(item)}
              />
            ))}
          </View>

          <Pressable
            style={styles.button}
            onPress={handleReview}
          >
            <Text style={styles.buttonText}>
              Kiểm tra lịch hẹn
            </Text>
          </Pressable>

          <Pressable
            style={styles.secondary}
            onPress={() => navigation.goBack()}
          >
            <Text style={styles.secondaryText}>
              Quay lại dịch vụ
            </Text>
          </Pressable>
        </>
      ) : (
        <>
          <BookingSummary
            service={service}
            customer={customer}
            date={date}
            time={time}
          />

          <Pressable
            style={styles.button}
            onPress={handleConfirm}
          >
            <Text style={styles.buttonText}>
              Xác nhận
            </Text>
          </Pressable>

          <Pressable
            style={styles.secondary}
            onPress={() => setReview(false)}
          >
            <Text style={styles.secondaryText}>
              Thay đổi lịch hẹn
            </Text>
          </Pressable>
        </>
      )}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: '#F8F3EB',
  },
  header: {
    backgroundColor: '#30241E',
    borderRadius: 20,
    padding: 24,
    marginBottom: 24,
  },
  headerTitle: {
    color: '#FFFFFF',
    fontSize: 25,
    fontWeight: 'bold',
  },
  headerText: {
    color: '#E8C887',
    fontSize: 17,
    marginTop: 10,
  },
  title: {
    fontSize: 19,
    fontWeight: 'bold',
    color: '#30241E',
    marginTop: 24,
    marginBottom: 14,
  },
  input: {
    backgroundColor: '#FFFFFF',
    padding: 17,
    fontSize: 17,
    borderRadius: 13,
    borderWidth: 1,
    borderColor: '#E4D8C8',
    marginBottom: 26,
    color: '#30241E',
  },
  times: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'space-between',
  },
  button: {
    backgroundColor: '#30241E',
    padding: 18,
    borderRadius: 14,
    alignItems: 'center',
    marginTop: 24,
  },
  buttonText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 18,
  },
  secondary: {
    borderWidth: 1,
    borderColor: '#A67C36',
    padding: 16,
    borderRadius: 14,
    alignItems: 'center',
    marginTop: 14,
    marginBottom: 30,
  },
  secondaryText: {
    color: '#A67C36',
    fontWeight: 'bold',
    fontSize: 16,
  },
});
```

**ConfirmationScreen:** 

Hiển thị thông báo đặt lịch thành công và toàn bộ thông tin lịch hẹn. Cho phép người dùng quay về trang chủ.

```
import React from 'react';
import {
  View,
  Text,
  ScrollView,
  Pressable,
  StyleSheet,
} from 'react-native';

import BookingSummary from '../components/BookingSummary';

export default function ConfirmationScreen({
  route,
  navigation,
}) {
  const { service, customer, date, time } = route.params;

  return (
    <ScrollView style={styles.container}>
      <View style={styles.success}>
        <View style={styles.circle}>
          <Text style={styles.check}>✓</Text>
        </View>

        <Text style={styles.title}>
          Đặt lịch thành công!
        </Text>

        <Text style={styles.subtitle}>
          Cảm ơn {customer} đã lựa chọn LUXE SPA.
        </Text>

        <Text style={styles.status}>
          Lịch hẹn đã được xác nhận giả lập
        </Text>
      </View>

      <BookingSummary
        service={service}
        customer={customer}
        date={date}
        time={time}
      />

      <Pressable
        style={styles.button}
        onPress={() => navigation.popToTop()}
      >
        <Text style={styles.buttonText}>
          Về trang chủ
        </Text>
      </Pressable>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F8F3EB',
    padding: 20,
  },
  success: {
    alignItems: 'center',
    paddingVertical: 30,
  },
  circle: {
    width: 100,
    height: 100,
    borderRadius: 50,
    backgroundColor: '#A67C36',
    alignItems: 'center',
    justifyContent: 'center',
    marginBottom: 25,
  },
  check: {
    color: '#FFFFFF',
    fontSize: 55,
    fontWeight: 'bold',
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#30241E',
    textAlign: 'center',
  },
  subtitle: {
    fontSize: 16,
    color: '#817269',
    textAlign: 'center',
    marginTop: 12,
    lineHeight: 25,
  },
  status: {
    color: '#A67C36',
    fontWeight: 'bold',
    marginTop: 15,
    textAlign: 'center',
  },
  button: {
    backgroundColor: '#30241E',
    padding: 19,
    borderRadius: 15,
    alignItems: 'center',
    marginTop: 15,
    marginBottom: 35,
  },
  buttonText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 18,
  },
});
```

**ServiceCard:** 

Hiển thị từng dịch vụ dưới dạng thẻ, giúp tái sử dụng giao diện và xử lý sự kiện lựa chọn dịch vụ.

```
import React from 'react';
import {
  View,
  Text,
  Image,
  Pressable,
  StyleSheet,
} from 'react-native';

export default function ServiceCard({ service, onPress }) {
  return (
    <Pressable
      onPress={onPress}
      style={({ pressed }) => [
        styles.card,
        { opacity: pressed ? 0.75 : 1 },
      ]}
    >
      <Image
        source={{ uri: service.image }}
        style={styles.image}
      />

      <View style={styles.content}>
        <Text style={styles.name}>{service.name}</Text>

        <Text style={styles.duration}>
          Thời lượng: {service.duration} phút
        </Text>

        <Text style={styles.price}>
          {service.price.toLocaleString('vi-VN')} đ
        </Text>

        <View style={styles.button}>
          <Text style={styles.buttonText}>
            Xem chi tiết →
          </Text>
        </View>
      </View>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#FFFFFF',
    borderRadius: 20,
    overflow: 'hidden',
    marginBottom: 20,
    elevation: 4,
    shadowColor: '#000',
    shadowOpacity: 0.1,
    shadowRadius: 8,
    shadowOffset: { width: 0, height: 3 },
  },
  image: {
    width: '100%',
    height: 190,
  },
  content: {
    padding: 18,
  },
  name: {
    fontSize: 22,
    fontWeight: 'bold',
    color: '#30241E',
  },
  duration: {
    fontSize: 15,
    color: '#817269',
    marginTop: 8,
  },
  price: {
    fontSize: 22,
    color: '#A67C36',
    fontWeight: 'bold',
    marginTop: 10,
  },
  button: {
    backgroundColor: '#30241E',
    padding: 14,
    borderRadius: 12,
    marginTop: 14,
    alignItems: 'center',
  },
  buttonText: {
    color: '#FFFFFF',
    fontWeight: 'bold',
    fontSize: 16,
  },
});
```

**DateSelector:** 

Hiển thị danh sách ngày hẹn, xử lý lựa chọn ngày và thay đổi màu sắc của ngày được chọn.

```
import React from 'react';
import {
  View,
  Text,
  Pressable,
  ScrollView,
  StyleSheet,
} from 'react-native';

export default function DateSelector({
  selectedDate,
  onSelect,
}) {
  const dates = Array.from({ length: 7 }, (_, index) => {
    const date = new Date();
    date.setDate(date.getDate() + index);

    return {
      value: `${date.getDate()}/${date.getMonth() + 1}/${date.getFullYear()}`,
      day: date.getDate(),
      weekday: [
        'CN', 'T2', 'T3', 'T4', 'T5', 'T6', 'T7'
      ][date.getDay()],
    };
  });

  return (
    <View>
      <Text style={styles.title}>Chọn ngày hẹn</Text>

      <ScrollView
        horizontal
        showsHorizontalScrollIndicator={false}
      >
        {dates.map((date) => {
          const active = selectedDate === date.value;

          return (
            <Pressable
              key={date.value}
              onPress={() => onSelect(date.value)}
              style={[
                styles.date,
                active && styles.active,
              ]}
            >
              <Text style={[
                styles.weekday,
                active && styles.activeText,
              ]}>
                {date.weekday}
              </Text>

              <Text style={[
                styles.day,
                active && styles.activeText,
              ]}>
                {date.day}
              </Text>
            </Pressable>
          );
        })}
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  title: {
    fontSize: 19,
    fontWeight: 'bold',
    color: '#30241E',
    marginBottom: 14,
  },
  date: {
    width: 65,
    paddingVertical: 16,
    borderRadius: 15,
    backgroundColor: '#FFFFFF',
    marginRight: 10,
    alignItems: 'center',
    borderWidth: 1,
    borderColor: '#E4D8C8',
  },
  active: {
    backgroundColor: '#30241E',
    borderColor: '#30241E',
  },
  weekday: {
    color: '#817269',
    fontSize: 14,
  },
  day: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#30241E',
    marginTop: 5,
  },
  activeText: {
    color: '#FFFFFF',
  },
});
```

**TimeSlot:** 

Hiển thị các khung giờ đặt lịch. Khi người dùng lựa chọn, khung giờ sẽ thay đổi màu sắc để nhận biết trạng thái.

```
import React from 'react';
import {
  Pressable,
  Text,
  StyleSheet,
} from 'react-native';

export default function TimeSlot({
  time,
  selected,
  onPress,
}) {
  return (
    <Pressable
      onPress={onPress}
      style={[
        styles.slot,
        selected && styles.selected,
      ]}
    >
      <Text style={[
        styles.text,
        selected && styles.selectedText,
      ]}>
        {time}
      </Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  slot: {
    width: '30%',
    paddingVertical: 15,
    backgroundColor: '#FFFFFF',
    borderRadius: 12,
    alignItems: 'center',
    borderWidth: 1,
    borderColor: '#E4D8C8',
    marginBottom: 12,
  },
  selected: {
    backgroundColor: '#A67C36',
    borderColor: '#A67C36',
  },
  text: {
    color: '#30241E',
    fontSize: 16,
    fontWeight: '600',
  },
  selectedText: {
    color: '#FFFFFF',
  },
});
```

**BookingSummary:** 

Tổng hợp thông tin khách hàng, dịch vụ, ngày giờ hẹn, thời lượng và tổng chi phí.

```
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

export default function BookingSummary({
  service,
  date,
  time,
  customer,
}) {
  const items = [
    ['Khách hàng', customer],
    ['Dịch vụ', service.name],
    ['Ngày hẹn', date],
    ['Giờ hẹn', time],
    ['Thời lượng', `${service.duration} phút`],
  ];

  return (
    <View style={styles.card}>
      <Text style={styles.title}>
        Thông tin lịch hẹn
      </Text>

      {items.map(([label, value]) => (
        <View key={label} style={styles.row}>
          <Text style={styles.label}>{label}</Text>
          <Text style={styles.value}>{value}</Text>
        </View>
      ))}

      <View style={styles.total}>
        <Text style={styles.totalLabel}>
          Tổng chi phí
        </Text>

        <Text style={styles.price}>
          {service.price.toLocaleString('vi-VN')} đ
        </Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#FFFFFF',
    borderRadius: 20,
    padding: 20,
    marginVertical: 15,
  },
  title: {
    fontSize: 21,
    fontWeight: 'bold',
    color: '#30241E',
    marginBottom: 15,
  },
  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    paddingVertical: 13,
    borderBottomWidth: 1,
    borderBottomColor: '#EEE6DA',
  },
  label: {
    color: '#817269',
    fontSize: 15,
    flex: 1,
  },
  value: {
    color: '#30241E',
    fontWeight: '600',
    fontSize: 15,
    flex: 1,
    textAlign: 'right',
  },
  total: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    marginTop: 20,
    alignItems: 'center',
  },
  totalLabel: {
    fontWeight: 'bold',
    fontSize: 16,
  },
  price: {
    color: '#A67C36',
    fontSize: 23,
    fontWeight: 'bold',
  },
});
```

ket qua

<img width="415" height="759" alt="image" src="https://github.com/user-attachments/assets/75d2c26a-a136-4e08-8af7-5205f6286d8e" />

<img width="417" height="764" alt="image" src="https://github.com/user-attachments/assets/195f82ff-318e-4e4c-84cd-116cce660dd3" />

<img width="409" height="744" alt="image" src="https://github.com/user-attachments/assets/4ec68f13-a2f3-484a-a2f6-1a03c8751d33" />

<img width="418" height="760" alt="image" src="https://github.com/user-attachments/assets/1dd6f27e-8526-4b32-87a6-12bf1939fd10" />

<img width="418" height="765" alt="image" src="https://github.com/user-attachments/assets/4a2d818f-f677-4c17-a2da-a2d4986cffb2" />
