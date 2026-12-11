@Tên bài nộp: ProductApp

@Link Expo: https://snack.expo.dev/@ten-tai-khoan-cua-ban/productapp`

App.js
```
import React from 'react';
import { View, Text, FlatList, StyleSheet } from 'react-native';
import ProductCard from './components/ProductCard';

const PRODUCTS = [
  {
    id: 'p1',
    name: 'Bàn phím cơ Keychron K2',
    price: '1.850.000đ',
    description: 'Bàn phím cơ không dây 75%, switch Red gõ êm, hỗ trợ Mac/Windows.',
    image: 'https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=400',
  },
  {
    id: 'p2',
    name: 'Chuột Logitech MX Master 3S',
    price: '2.390.000đ',
    description: 'Chuột công thái học cảm biến 8000 DPI, cuộn từ tính MagSpeed mượt mà.',
    image: 'https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?w=400',
  },
  {
    id: 'p3',
    name: 'Tai nghe Sony WH-1000XM5',
    price: '6.490.000đ',
    description: 'Tai nghe chụp tai chống ồn chủ động, pin 30 giờ, đàm thoại rõ nét.',
    image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400',
  },
  {
    id: 'p4',
    name: 'Màn hình LG UltraGear 27"',
    price: '5.990.000đ',
    description: 'Màn hình IPS 27 inch Full HD, tần số quét 144Hz, phản hồi 1ms.',
    image: 'https://images.unsplash.com/photo-1527443224154-c4a3942d3acf?w=400',
  },
  {
    id: 'p5',
    name: 'Ổ cứng SSD Samsung T7 1TB',
    price: '2.450.000đ',
    description: 'Ổ cứng di động NVMe tốc độ đọc lên tới 1.050 MB/s, vỏ kim loại nhỏ gọn.',
    image: 'https://images.unsplash.com/photo-1597872200969-2b65d56bd16b?w=400',
  },
  {
    id: 'p6',
    name: 'Webcam Full HD 1080p',
    price: '1.150.000đ',
    description: 'Webcam góc rộng tích hợp micro kép, tự động cân bằng sáng khi họp online.',
    image: 'https://images.unsplash.com/photo-1587614382346-4ec70e388b28?w=400',
  },
];

export default function App() {
  return (
    <View style={styles.screen}>
      <View style={styles.header}>
        <Text style={styles.headerTitle}>TECH STORE - ĐOÀN MAI NHẬT ANH</Text>
        <Text style={styles.headerSubtitle}>Danh sách thiết bị công nghệ nổi bật</Text>
      </View>

      <FlatList
        data={PRODUCTS}
        keyExtractor={(item) => item.id}
        contentContainerStyle={styles.listContent}
        renderItem={({ item }) => (
          <ProductCard
            name={item.name}
            price={item.price}
            description={item.description}
            image={item.image}
          />
        )}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    backgroundColor: '#f1f5f9',
  },
  header: {
    paddingTop: 48,
    paddingBottom: 16,
    paddingHorizontal: 16,
    backgroundColor: '#0f172a',
  },
  headerTitle: {
    color: '#38bdf8',
    fontSize: 18,
    fontWeight: 'bold',
  },
  headerSubtitle: {
    color: '#cbd5e1',
    fontSize: 13,
    marginTop: 4,
  },
  listContent: {
    padding: 16,
    paddingBottom: 28,
  },
});
```

ProductCard.js
```
import React from 'react';
import { View, Text, Image, StyleSheet } from 'react-native';

export default function ProductCard({ name, price, description, image }) {
  return (
    <View style={styles.card}>
      <Image source={{ uri: image }} style={styles.image} resizeMode="cover" />
      <View style={styles.info}>
        <Text style={styles.name}>{name}</Text>
        <Text style={styles.price}>{price}</Text>
        <Text style={styles.description} numberOfLines={2}>
          {description}
        </Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    flexDirection: 'row',
    backgroundColor: '#ffffff',
    borderRadius: 12,
    padding: 12,
    marginBottom: 12,
    borderWidth: 1,
    borderColor: '#e2e8f0',
    alignItems: 'center',
  },
  image: {
    width: 88,
    height: 88,
    borderRadius: 8,
    backgroundColor: '#e2e8f0',
  },
  info: {
    flex: 1,
    marginLeft: 12,
  },
  name: {
    fontSize: 15,
    fontWeight: 'bold',
    color: '#0f172a',
  },
  price: {
    fontSize: 14,
    fontWeight: 'bold',
    color: '#0284c7',
    marginTop: 4,
  },
  description: {
    fontSize: 13,
    color: '#475569',
    marginTop: 4,
    lineHeight: 18,
  },
});
```

Kết quả hiển thị

<img width="416" height="772" alt="image" src="https://github.com/user-attachments/assets/0c217ae6-1104-48ad-9e0e-e209753e8509" />
