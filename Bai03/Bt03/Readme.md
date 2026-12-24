link bai tap

https://snack.expo.dev/@doanmainhatanh/screenapp

App.js là thành phần chính của ứng dụng ScreenApp, có nhiệm vụ:
- Quản lý dữ liệu danh sách 6 sản phẩm.
- Sử dụng useWindowDimensions để lấy chiều rộng và chiều cao vùng hiển thị.
- Tính toán số cột và kích thước thẻ sản phẩm.
- Tự động cập nhật bố cục khi kích thước màn hình thay đổi.
- Truyền dữ liệu đến các Component con thông qua props.
- Tổ chức và hiển thị toàn bộ giao diện ứng dụng.

```

import React from 'react';
import {
  View,
  Text,
  ScrollView,
  StyleSheet,
  StatusBar,
  useWindowDimensions,
} from 'react-native';

import ScreenInfo from './components/ScreenInfo';
import ProductCard from './components/ProductCard';

const products = [
  {
    id: '1',
    name: 'Nồi chiên không dầu',
    category: 'Thiết bị nhà bếp',
    price: '1.590.000 đ',
    icon: '🍳',
    color: '#FDE68A',
  },
  {
    id: '2',
    name: 'Nồi cơm điện',
    category: 'Thiết bị nhà bếp',
    price: '890.000 đ',
    icon: '🍚',
    color: '#BFDBFE',
  },
  {
    id: '3',
    name: 'Quạt điện',
    category: 'Thiết bị làm mát',
    price: '650.000 đ',
    icon: '🌀',
    color: '#A7F3D0',
  },
  {
    id: '4',
    name: 'Ấm siêu tốc',
    category: 'Thiết bị nhà bếp',
    price: '350.000 đ',
    icon: '☕',
    color: '#FBCFE8',
  },
  {
    id: '5',
    name: 'Máy xay sinh tố',
    category: 'Thiết bị nhà bếp',
    price: '790.000 đ',
    icon: '🥤',
    color: '#DDD6FE',
  },
  {
    id: '6',
    name: 'Máy hút bụi',
    category: 'Thiết bị vệ sinh',
    price: '2.190.000 đ',
    icon: '🧹',
    color: '#FED7AA',
  },
];

export default function App() {
  const { width, height } =
    useWindowDimensions();

  const columns =
    width < 500 ? 1 :
    width < 850 ? 2 : 3;

  const padding = 16;
  const gap = 12;

  const cardWidth =
    (width - padding * 2 -
      gap * (columns - 1)) / columns;

  return (
    <View style={styles.container}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#10243E"
      />

      <ScrollView
        contentContainerStyle={styles.scroll}
        showsVerticalScrollIndicator={false}
      >
        <Text style={styles.title}>
          SCREEN APP
        </Text>

        <Text style={styles.subtitle}>
          Cửa hàng đồ gia dụng thông minh
        </Text>

        <ScreenInfo
          width={width}
          height={height}
          columns={columns}
        />

        <Text style={styles.sectionTitle}>
          DANH SÁCH SẢN PHẨM
        </Text>

        <Text style={styles.description}>
          Khám phá 6 sản phẩm dành cho gia đình
        </Text>

        <View style={styles.productList}>
          {products.map((product) => (
            <ProductCard
              key={product.id}
              product={product}
              cardWidth={cardWidth}
            />
          ))}
        </View>

        <Text style={styles.footer}>
          SCREEN APP - ĐOÀN MAI NHẬT ANH
        </Text>
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#10243E',
  },
  scroll: {
    padding: 16,
    paddingTop: 55,
    paddingBottom: 30,
  },
  title: {
    color: '#FFFFFF',
    fontSize: 32,
    fontWeight: 'bold',
  },
  subtitle: {
    color: '#A7C8EE',
    fontSize: 16,
    marginTop: 5,
    marginBottom: 22,
  },
  sectionTitle: {
    color: '#FFFFFF',
    fontSize: 21,
    fontWeight: 'bold',
  },
  description: {
    color: '#B5C9E3',
    fontSize: 14,
    marginTop: 5,
    marginBottom: 16,
  },
  productList: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    columnGap: 12,
  },
  footer: {
    color: '#A7C8EE',
    textAlign: 'center',
    fontSize: 12,
    marginTop: 20,
  },
});

```

ScreenInfo.js
- Hiển thị chiều rộng và chiều cao vùng hiển thị.
- Xác định màn hình đang ở chế độ ngang hay dọc.
- Hiển thị số cột hiện tại.
- Nhận dữ liệu từ App.js thông qua props.
- Cập nhật thông tin khi kích thước màn hình thay đổi.

```

import React from 'react';
import {
  View,
  Text,
  StyleSheet,
} from 'react-native';

export default function ScreenInfo({
  width,
  height,
  columns,
}) {
  const isLandscape = width > height;

  return (
    <View style={styles.container}>
      <Text style={styles.title}>
        THÔNG TIN MÀN HÌNH
      </Text>

      <View style={styles.row}>
        <View style={styles.item}>
          <Text style={styles.label}>
            Chiều rộng
          </Text>
          <Text style={styles.value}>
            {Math.round(width)} dp
          </Text>
        </View>

        <View style={styles.item}>
          <Text style={styles.label}>
            Chiều cao
          </Text>
          <Text style={styles.value}>
            {Math.round(height)} dp
          </Text>
        </View>
      </View>

      <Text style={styles.orientation}>
        {isLandscape
          ? '↔ Chế độ màn hình ngang'
          : '↕ Chế độ màn hình dọc'}
      </Text>

      <Text style={styles.columns}>
        Số cột hiển thị: {columns}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    backgroundColor: '#203D5D',
    padding: 20,
    borderRadius: 20,
    marginBottom: 20,
  },
  title: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 15,
  },
  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
  },
  item: {
    width: '48%',
    backgroundColor: '#10243E',
    padding: 15,
    borderRadius: 12,
  },
  label: {
    color: '#B5C9E3',
    fontSize: 14,
  },
  value: {
    color: '#FFFFFF',
    fontSize: 24,
    fontWeight: 'bold',
    marginTop: 5,
  },
  orientation: {
    color: '#5EEAD4',
    fontSize: 17,
    fontWeight: 'bold',
    marginTop: 18,
  },
  columns: {
    color: '#FFFFFF',
    fontSize: 16,
    marginTop: 8,
  },
});

```

ProductCard.js
- Hiển thị thông tin của từng sản phẩm.
- Hiển thị biểu tượng, tên, danh mục, giá bán và trạng thái còn hàng.
- Nhận dữ liệu sản phẩm và chiều rộng thẻ thông qua props.
- Tự động thay đổi kích thước theo bố cục màn hình.
- Có khả năng tái sử dụng cho cả 6 sản phẩm.
- Giúp mã nguồn ngắn gọn, dễ quản lý và bảo trì.

```

import React from 'react';
import {
  View,
  Text,
  StyleSheet,
} from 'react-native';

export default function ProductCard({
  product,
  cardWidth,
}) {
  return (
    <View
      style={[
        styles.card,
        { width: cardWidth },
      ]}
    >
      <View
        style={[
          styles.imageBox,
          { backgroundColor: product.color },
        ]}
      >
        <Text style={styles.icon}>
          {product.icon}
        </Text>
      </View>

      <View style={styles.content}>
        <Text style={styles.name}>
          {product.name}
        </Text>

        <Text style={styles.category}>
          {product.category}
        </Text>

        <Text style={styles.price}>
          {product.price}
        </Text>

        <View style={styles.badge}>
          <Text style={styles.badgeText}>
            Còn hàng
          </Text>
        </View>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#FFFFFF',
    borderRadius: 18,
    overflow: 'hidden',
    marginBottom: 15,
    elevation: 4,
  },
  imageBox: {
    height: 140,
    justifyContent: 'center',
    alignItems: 'center',
  },
  icon: {
    fontSize: 65,
  },
  content: {
    padding: 16,
  },
  name: {
    fontSize: 18,
    fontWeight: 'bold',
    color: '#10243E',
  },
  category: {
    color: '#64748B',
    fontSize: 14,
    marginTop: 5,
  },
  price: {
    color: '#DC2626',
    fontSize: 20,
    fontWeight: 'bold',
    marginTop: 10,
  },
  badge: {
    alignSelf: 'flex-start',
    backgroundColor: '#DCFCE7',
    paddingHorizontal: 12,
    paddingVertical: 6,
    borderRadius: 8,
    marginTop: 10,
  },
  badgeText: {
    color: '#15803D',
    fontWeight: 'bold',
  },
});

```

ket qua

<img width="417" height="757" alt="image" src="https://github.com/user-attachments/assets/cc9dddb1-be9d-4eec-a820-9fd9a1d702ce" />

<img width="801" height="757" alt="image" src="https://github.com/user-attachments/assets/828dc418-2504-4f39-aa78-7478ac528c32" />

<img width="1125" height="755" alt="image" src="https://github.com/user-attachments/assets/e5e91cc2-b90f-4911-9b50-713474e3a544" />
