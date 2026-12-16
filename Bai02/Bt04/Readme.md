Link bai tap

https://snack.expo.dev/@doanmainhatanh/-multiscreenapp

- **App.js:** Khởi tạo ứng dụng và quản lý điều hướng giữa ba màn hình bằng Stack Navigation.

```
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

import HomeScreen from './components/HomeScreen.js';
import ListScreen from './components/ListScreen.js';
import DetailScreen from './components/DetailScreen.js';

const Stack = createNativeStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator
        initialRouteName="Home"
        screenOptions={{
          headerStyle: {
            backgroundColor: '#0f172a',
          },
          headerTintColor: '#ffffff',
          headerTitleStyle: {
            fontWeight: 'bold',
            fontSize: 16,
          },
        }}
      >
        <Stack.Screen
          name="Home"
          component={HomeScreen}
          options={{
            title: 'Trang chủ - Đoàn Mai Nhật Anh',
          }}
        />

        <Stack.Screen
          name="List"
          component={ListScreen}
          options={{
            title: 'Danh sách dịch vụ quán net',
          }}
        />

        <Stack.Screen
          name="Detail"
          component={DetailScreen}
          options={{
            title: 'Chi tiết dịch vụ',
          }}
        />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

- **HomeScreen.js:** Hiển thị trang chủ, giới thiệu quán net Gaming Center và chuyển đến danh sách dịch vụ.

```
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
} from 'react-native';

export default function HomeScreen({ navigation }) {
  return (
    <View style={styles.container}>
      <Text style={styles.icon}>🎮</Text>

      <Text style={styles.title}>
        GAMING CENTER
      </Text>

      <Text style={styles.subtitle}>
        Chào mừng đến với quán net
      </Text>

      <Text style={styles.name}>
        Đoàn Mai Nhật Anh
      </Text>

      <Text style={styles.description}>
        Trải nghiệm không gian gaming hiện đại,
        máy tính cấu hình cao và nhiều dịch vụ hấp dẫn.
      </Text>

      <TouchableOpacity
        style={styles.button}
        onPress={() => navigation.navigate('List')}
      >
        <Text style={styles.buttonText}>
          Xem danh sách dịch vụ →
        </Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0f172a',
    justifyContent: 'center',
    alignItems: 'center',
    padding: 25,
  },
  icon: {
    fontSize: 80,
    marginBottom: 20,
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    color: '#38bdf8',
  },
  subtitle: {
    fontSize: 19,
    color: '#ffffff',
    marginTop: 15,
  },
  name: {
    fontSize: 18,
    color: '#facc15',
    marginTop: 12,
    fontWeight: 'bold',
  },
  description: {
    color: '#cbd5e1',
    fontSize: 16,
    textAlign: 'center',
    lineHeight: 25,
    marginVertical: 25,
  },
  button: {
    backgroundColor: '#0284c7',
    padding: 18,
    borderRadius: 12,
    width: '100%',
  },
  buttonText: {
    color: '#ffffff',
    fontWeight: 'bold',
    fontSize: 16,
    textAlign: 'center',
  },
});
```

- **ListScreen.js:** Hiển thị danh sách 6 dịch vụ của quán net, bao gồm tên, biểu tượng và giá tiền.

```
import React from 'react';
import {
  View,
  Text,
  FlatList,
  TouchableOpacity,
  StyleSheet,
} from 'react-native';

const services = [
  {
    id: '1',
    icon: '🖥️',
    name: 'Máy thường',
    price: '8.000đ/giờ',
    description: 'Máy tính phục vụ học tập, giải trí và chơi game cơ bản.',
  },
  {
    id: '2',
    icon: '🎮',
    name: 'Máy Gaming VIP',
    price: '15.000đ/giờ',
    description: 'Máy tính cấu hình cao, màn hình tần số quét cao, chơi game mượt mà.',
  },
  {
    id: '3',
    icon: '👑',
    name: 'Phòng Gaming Premium',
    price: '25.000đ/giờ',
    description: 'Không gian cao cấp, ghế gaming và thiết bị hiện đại.',
  },
  {
    id: '4',
    icon: '🍜',
    name: 'Mì trứng',
    price: '20.000đ',
    description: 'Mì nóng ăn kèm trứng, phục vụ tại máy.',
  },
  {
    id: '5',
    icon: '🥤',
    name: 'Nước giải khát',
    price: '15.000đ',
    description: 'Các loại nước giải khát phục vụ khách hàng.',
  },
  {
    id: '6',
    icon: '🍟',
    name: 'Đồ ăn nhẹ',
    price: '25.000đ',
    description: 'Khoai tây chiên và các món ăn nhẹ.',
  },
];

export default function ListScreen({ navigation }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>
        DỊCH VỤ GAMING CENTER
      </Text>

      <FlatList
        data={services}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <TouchableOpacity
            style={styles.card}
            onPress={() =>
              navigation.navigate('Detail', { item })
            }
          >
            <Text style={styles.icon}>{item.icon}</Text>

            <View style={styles.info}>
              <Text style={styles.name}>{item.name}</Text>
              <Text style={styles.price}>{item.price}</Text>
            </View>

            <Text style={styles.arrow}>›</Text>
          </TouchableOpacity>
        )}
      />

      <TouchableOpacity
        style={styles.button}
        onPress={() => navigation.goBack()}
      >
        <Text style={styles.buttonText}>
          ← Quay lại trang chủ
        </Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
    backgroundColor: '#f1f5f9',
  },
  title: {
    fontSize: 21,
    fontWeight: 'bold',
    color: '#0f172a',
    textAlign: 'center',
    marginVertical: 20,
  },
  card: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#ffffff',
    padding: 18,
    borderRadius: 12,
    marginBottom: 12,
    borderWidth: 1,
    borderColor: '#cbd5e1',
  },
  icon: {
    fontSize: 35,
    marginRight: 15,
  },
  info: {
    flex: 1,
  },
  name: {
    fontSize: 17,
    fontWeight: 'bold',
    color: '#0f172a',
  },
  price: {
    fontSize: 15,
    color: '#0284c7',
    marginTop: 6,
  },
  arrow: {
    fontSize: 30,
    color: '#0284c7',
  },
  button: {
    backgroundColor: '#0f172a',
    padding: 15,
    borderRadius: 10,
    marginTop: 10,
  },
  buttonText: {
    color: '#ffffff',
    textAlign: 'center',
    fontWeight: 'bold',
  },
});
```

- **DetailScreen.js:** Hiển thị thông tin chi tiết, giá tiền và mô tả của dịch vụ được chọn. Cho phép quay lại danh sách hoặc trang chủ.

```
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet,
} from 'react-native';

export default function DetailScreen({ navigation, route }) {
  const { item } = route.params;

  return (
    <View style={styles.container}>
      <View style={styles.card}>
        <Text style={styles.icon}>{item.icon}</Text>

        <Text style={styles.title}>{item.name}</Text>

        <Text style={styles.price}>{item.price}</Text>

        <View style={styles.line} />

        <Text style={styles.label}>
          Thông tin dịch vụ
        </Text>

        <Text style={styles.description}>
          {item.description}
        </Text>
      </View>

      <TouchableOpacity
        style={styles.button}
        onPress={() => navigation.goBack()}
      >
        <Text style={styles.buttonText}>
          ← Quay lại danh sách
        </Text>
      </TouchableOpacity>

      <TouchableOpacity
        style={styles.homeButton}
        onPress={() => navigation.popToTop()}
      >
        <Text style={styles.buttonText}>
          Về trang chủ
        </Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f1f5f9',
    padding: 20,
    justifyContent: 'center',
  },
  card: {
    backgroundColor: '#ffffff',
    borderRadius: 20,
    padding: 25,
    alignItems: 'center',
    borderWidth: 1,
    borderColor: '#cbd5e1',
  },
  icon: {
    fontSize: 80,
    marginBottom: 20,
  },
  title: {
    fontSize: 25,
    fontWeight: 'bold',
    color: '#0f172a',
    textAlign: 'center',
  },
  price: {
    fontSize: 23,
    fontWeight: 'bold',
    color: '#0284c7',
    marginVertical: 15,
  },
  line: {
    height: 1,
    backgroundColor: '#cbd5e1',
    width: '100%',
    marginVertical: 15,
  },
  label: {
    fontSize: 19,
    fontWeight: 'bold',
    marginBottom: 12,
  },
  description: {
    fontSize: 16,
    lineHeight: 25,
    textAlign: 'center',
    color: '#475569',
  },
  button: {
    backgroundColor: '#0284c7',
    padding: 17,
    borderRadius: 12,
    marginTop: 25,
  },
  homeButton: {
    backgroundColor: '#0f172a',
    padding: 17,
    borderRadius: 12,
    marginTop: 12,
  },
  buttonText: {
    color: '#ffffff',
    fontWeight: 'bold',
    textAlign: 'center',
    fontSize: 16,
  },
});
```

- **package.json:** Khai báo và quản lý các thư viện cần thiết cho ứng dụng.

```
{
  "dependencies": {
    "react-native-screens": "3.31.1",
    "@react-navigation/native": "^7.0.0",
    "@react-navigation/native-stack": "^7.0.0",
    "react-native-safe-area-context": "4.10.5"
  }
}
```

---

ket qua cuoi cung:

<img width="418" height="758" alt="image" src="https://github.com/user-attachments/assets/9a1866b0-a12b-416d-950a-bc67b2d0b110" />

<img width="415" height="769" alt="image" src="https://github.com/user-attachments/assets/ed8029c5-39b9-4663-a015-8d6822403fcc" />

<img width="416" height="759" alt="image" src="https://github.com/user-attachments/assets/cb0ce8ea-bda5-4166-bcc2-727ddb487411" />
