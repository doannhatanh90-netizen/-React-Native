link bai tap

https://snack.expo.dev/@doanmainhatanh/-shoppingapp

App.js

Là tập tin chính, có vai trò khởi tạo và quản lý toàn bộ ứng dụng ShoppingApp.

Import các thư viện và component cần thiết.

Khởi tạo Redux Provider để chia sẻ trạng thái giỏ hàng.

Quản lý điều hướng giữa các màn hình.

Hiển thị danh sách sản phẩm, chi tiết sản phẩm và giỏ hàng.

Kết nối các component thành một ứng dụng hoàn chỉnh.

Quản lý bố cục và giao diện tổng thể.

```
import React, { useState } from 'react';

import {
  SafeAreaView,
  View,
  Text,
  TextInput,
  ScrollView,
  TouchableOpacity,
  StyleSheet,
  StatusBar,
  Platform
} from 'react-native';

import {
  Provider,
  useSelector,
  useDispatch
} from 'react-redux';

import {
  store,
  clearCart,
  selectQuantity,
  selectTotal
} from './store';

import { products, money } from './products';

import ProductCard from './ProductCard';
import ProductDetail from './ProductDetail';
import CartItem from './CartItem';
import CartBadge from './CartBadge';
import CartSummary from './CartSummary';

function ShoppingApp() {
  const [screen, setScreen] = useState('Home');
  const [selected, setSelected] = useState(null);
  const [search, setSearch] = useState('');
  const [category, setCategory] = useState('Tất cả');
  const [order, setOrder] = useState(null);

  const [customer, setCustomer] = useState('Đoàn Mai Nhật Anh');
  const [phone, setPhone] = useState('');
  const [address, setAddress] = useState('');
  const [error, setError] = useState('');

  const cart = useSelector(state => state.cart);
  const quantity = useSelector(selectQuantity);
  const total = useSelector(selectTotal);
  const dispatch = useDispatch();

  const categories = [
    'Tất cả',
    'Nhà bếp',
    'Điện gia dụng',
    'Vệ sinh nhà cửa'
  ];

  const filteredProducts = products.filter(p =>
    p.name.toLowerCase().includes(search.trim().toLowerCase()) &&
    (category === 'Tất cả' || p.category === category)
  );

  const titles = {
    Home: 'NHẬT ANH HOME',
    Detail: 'Chi tiết sản phẩm',
    Cart: 'Giỏ hàng của bạn',
    Checkout: 'Thanh toán',
    Success: 'Đặt hàng thành công'
  };

  const placeOrder = () => {
    if (!customer.trim() || !phone.trim() || !address.trim()) {
      setError('Vui lòng nhập đầy đủ thông tin giao hàng.');
      return;
    }

    if (!/^[0-9]{10}$/.test(phone.trim())) {
      setError('Số điện thoại phải gồm 10 chữ số.');
      return;
    }

    if (quantity === 0) {
      setError('Giỏ hàng đang trống.');
      return;
    }

    setOrder({
      customer: customer.trim(),
      phone: phone.trim(),
      address: address.trim(),
      quantity,
      total
    });

    setError('');
    dispatch(clearCart());
    setScreen('Success');
  };

  return (
    <SafeAreaView style={s.container}>
      <StatusBar
        barStyle="light-content"
        backgroundColor="#14532d"
      />

      <View style={s.header}>
        {screen !== 'Home' && (
          <TouchableOpacity
            onPress={() =>
              setScreen(
                screen === 'Checkout' ? 'Cart' : 'Home'
              )
            }
          >
            <Text style={s.back}>‹</Text>
          </TouchableOpacity>
        )}

        <View style={{ flex: 1 }}>
          <Text style={s.headerTitle}>
            {titles[screen]}
          </Text>

          <Text style={s.student}>
            Đoàn Mai Nhật Anh
          </Text>
        </View>

        <CartBadge onPress={() => setScreen('Cart')} />
      </View>

      <ScrollView
        key={screen}
        showsVerticalScrollIndicator={false}
        keyboardShouldPersistTaps="handled"
      >

        {screen === 'Home' && (
          <View style={s.content}>

            <View style={s.banner}>
              <Text style={s.bannerSmall}>
                NHẬT ANH HOME • SHOPPINGAPP
              </Text>

              <Text style={s.bannerTitle}>
                Gia dụng thông minh
              </Text>

              <Text style={s.bannerText}>
                Tiện nghi cho mọi gia đình
              </Text>

              <Text style={s.bannerIcon}>
                🍳 🍚 🏠
              </Text>

              <View style={s.offer}>
                <Text style={s.offerText}>
                  MIỄN PHÍ VẬN CHUYỂN
                </Text>
              </View>
            </View>

            <View style={s.searchBox}>
              <Text style={{ fontSize: 20 }}>🔍</Text>

              <TextInput
                style={s.search}
                placeholder="Tìm kiếm đồ gia dụng..."
                placeholderTextColor="#94a3b8"
                value={search}
                onChangeText={setSearch}
              />
            </View>

            <Text style={s.sectionTitle}>
              Danh mục sản phẩm
            </Text>

            <ScrollView
              horizontal
              showsHorizontalScrollIndicator={false}
              style={{ marginBottom: 20 }}
            >
              {categories.map(c => (
                <TouchableOpacity
                  key={c}
                  style={[
                    s.category,
                    category === c && s.activeCategory
                  ]}
                  onPress={() => setCategory(c)}
                >
                  <Text
                    style={[
                      s.categoryText,
                      category === c && { color: 'white' }
                    ]}
                  >
                    {c}
                  </Text>
                </TouchableOpacity>
              ))}
            </ScrollView>

            <Text style={s.sectionTitle}>
              🔥 Sản phẩm nổi bật
            </Text>

            <Text style={s.subtitle}>
              Hiển thị {filteredProducts.length} sản phẩm
            </Text>

            {filteredProducts.length === 0 && (
              <Text style={s.subtitle}>
                Không tìm thấy sản phẩm phù hợp.
              </Text>
            )}

            <View style={s.grid}>
              {filteredProducts.map(product => (
                <ProductCard
                  key={product.id}
                  product={product}
                  onPress={() => {
                    setSelected(product);
                    setScreen('Detail');
                  }}
                />
              ))}
            </View>

            <View style={s.shopInfo}>
              <Text style={s.sectionTitle}>
                🏠 NHẬT ANH HOME
              </Text>

              <Text style={s.subtitle}>
                Chất lượng - Tiện lợi - Tiết kiệm
              </Text>

              <Text style={s.subtitle}>
                ShoppingApp - Bài thực hành Bt10
              </Text>
            </View>
          </View>
        )}

        {screen === 'Detail' && selected && (
          <ProductDetail
            product={selected}
            onCart={() => setScreen('Cart')}
            onBack={() => setScreen('Home')}
          />
        )}

        {screen === 'Cart' && (
          <View style={s.content}>

            <Text style={s.sectionTitle}>
              Giỏ hàng ({quantity})
            </Text>

            {cart.length === 0 ? (
              <View style={s.empty}>
                <Text style={{ fontSize: 75 }}>🛒</Text>

                <Text style={s.sectionTitle}>
                  Giỏ hàng đang trống
                </Text>

                <Text style={s.subtitle}>
                  Hãy chọn những sản phẩm bạn yêu thích.
                </Text>

                <TouchableOpacity
                  style={s.primary}
                  onPress={() => setScreen('Home')}
                >
                  <Text style={s.white}>
                    Mua sắm ngay
                  </Text>
                </TouchableOpacity>
              </View>
            ) : (
              <>
                {cart.map(item => (
                  <CartItem key={item.id} item={item} />
                ))}

                <CartSummary
                  onCheckout={() => {
                    setError('');
                    setScreen('Checkout');
                  }}
                />

                <TouchableOpacity
                  style={s.secondary}
                  onPress={() => setScreen('Home')}
                >
                  <Text style={s.link}>
                    ← Tiếp tục mua sắm
                  </Text>
                </TouchableOpacity>
              </>
            )}
          </View>
        )}

        {screen === 'Checkout' && (
          <View style={s.content}>
            <View style={s.panel}>

              <Text style={s.sectionTitle}>
                📦 Thông tin giao hàng
              </Text>

              <Text style={s.label}>Họ và tên</Text>

              <TextInput
                style={s.input}
                value={customer}
                onChangeText={setCustomer}
                placeholder="Nhập họ và tên"
              />

              <Text style={s.label}>Số điện thoại</Text>

              <TextInput
                style={s.input}
                value={phone}
                onChangeText={setPhone}
                placeholder="Nhập số điện thoại"
                keyboardType="phone-pad"
                maxLength={10}
              />

              <Text style={s.label}>Địa chỉ giao hàng</Text>

              <TextInput
                style={[s.input, { height: 80 }]}
                value={address}
                onChangeText={setAddress}
                placeholder="Nhập địa chỉ"
                multiline
              />

              <Text style={s.label}>
                Phương thức thanh toán
              </Text>

              <View style={s.payment}>
                <Text style={s.paymentText}>
                  💵 Thanh toán khi nhận hàng (COD)
                </Text>
              </View>
            </View>

            <View style={s.panel}>
              <Text style={s.sectionTitle}>
                Chi tiết đơn hàng
              </Text>

              {cart.map(item => (
                <View key={item.id} style={s.orderRow}>
                  <Text style={{ flex: 1 }}>
                    {item.name} x{item.quantity}
                  </Text>

                  <Text style={s.orderPrice}>
                    {money(item.price * item.quantity)}
                  </Text>
                </View>
              ))}

              <Text style={s.line}>
                Tổng số lượng: {quantity} sản phẩm
              </Text>

              <Text style={s.line}>
                Phí vận chuyển: Miễn phí
              </Text>

              <Text style={s.total}>
                {money(total)}
              </Text>

              {error !== '' && (
                <Text style={s.error}>{error}</Text>
              )}

              <TouchableOpacity
                style={[
                  s.primary,
                  quantity === 0 && { opacity: 0.4 }
                ]}
                disabled={quantity === 0}
                onPress={placeOrder}
              >
                <Text style={s.white}>
                  Xác nhận đặt hàng
                </Text>
              </TouchableOpacity>
            </View>
          </View>
        )}

        {screen === 'Success' && (
          <View style={s.empty}>
            <Text style={{ fontSize: 90 }}>✅</Text>

            <Text style={s.success}>
              Đặt hàng thành công!
            </Text>

            <Text style={s.subtitle}>
              Cảm ơn bạn đã mua sắm tại NHẬT ANH HOME.
            </Text>

            {order && (
              <View style={s.panel}>
                <Text style={s.sectionTitle}>
                  Thông tin đơn hàng
                </Text>

                <Text style={s.line}>
                  Khách hàng: {order.customer}
                </Text>

                <Text style={s.line}>
                  Điện thoại: {order.phone}
                </Text>

                <Text style={s.line}>
                  Địa chỉ: {order.address}
                </Text>

                <Text style={s.line}>
                  Số lượng: {order.quantity} sản phẩm
                </Text>

                <Text style={s.total}>
                  {money(order.total)}
                </Text>

                <Text style={s.successNote}>
                  ✓ Đơn hàng đã được xác nhận giả lập
                </Text>
              </View>
            )}

            <TouchableOpacity
              style={s.primary}
              onPress={() => setScreen('Home')}
            >
              <Text style={s.white}>
                Về trang chủ
              </Text>
            </TouchableOpacity>
          </View>
        )}

      </ScrollView>

      <View style={s.footer}>
        <TouchableOpacity
          style={s.tab}
          onPress={() => setScreen('Home')}
        >
          <Text style={{ fontSize: 24 }}>🏠</Text>
          <Text style={s.tabText}>Trang chủ</Text>
        </TouchableOpacity>

        <TouchableOpacity
          style={s.tab}
          onPress={() => setScreen('Cart')}
        >
          <Text style={{ fontSize: 24 }}>🛒</Text>
          <Text style={s.tabText}>
            Giỏ hàng ({quantity})
          </Text>
        </TouchableOpacity>
      </View>
    </SafeAreaView>
  );
}

export default function App() {
  return (
    <Provider store={store}>
      <ShoppingApp />
    </Provider>
  );
}

const s = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f8f5ec',
    paddingTop:
      Platform.OS === 'android'
        ? StatusBar.currentHeight || 0
        : 0
  },

  header: {
    backgroundColor: '#14532d',
    paddingHorizontal: 17,
    paddingVertical: 20,
    flexDirection: 'row',
    alignItems: 'center'
  },

  headerTitle: {
    fontSize: 21,
    fontWeight: 'bold',
    color: 'white'
  },

  student: {
    color: '#bbf7d0',
    fontSize: 13,
    marginTop: 5
  },

  back: {
    color: 'white',
    fontSize: 40,
    marginRight: 13
  },

  content: {
    padding: 15
  },

  banner: {
    backgroundColor: '#15803d',
    borderRadius: 22,
    padding: 22,
    marginBottom: 20
  },

  bannerSmall: {
    color: '#fde68a',
    fontWeight: 'bold',
    fontSize: 11,
    letterSpacing: 1
  },

  bannerTitle: {
    color: 'white',
    fontSize: 29,
    fontWeight: 'bold',
    marginVertical: 10
  },

  bannerText: {
    color: '#dcfce7',
    fontSize: 15
  },

  bannerIcon: {
    fontSize: 45,
    marginTop: 15
  },

  offer: {
    backgroundColor: '#fef3c7',
    padding: 10,
    borderRadius: 10,
    marginTop: 15,
    alignSelf: 'flex-start'
  },

  offerText: {
    color: '#92400e',
    fontSize: 11,
    fontWeight: 'bold'
  },

  searchBox: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: 'white',
    borderRadius: 15,
    paddingHorizontal: 15,
    marginBottom: 20,
    borderWidth: 1,
    borderColor: '#dcfce7'
  },

  search: {
    flex: 1,
    padding: 13,
    fontSize: 15
  },

  sectionTitle: {
    fontSize: 21,
    fontWeight: 'bold',
    color: '#14532d',
    marginBottom: 10
  },

  subtitle: {
    color: '#64748b',
    fontSize: 14,
    marginBottom: 15
  },

  category: {
    backgroundColor: 'white',
    borderRadius: 20,
    paddingHorizontal: 15,
    paddingVertical: 10,
    marginRight: 8,
    borderWidth: 1,
    borderColor: '#bbf7d0'
  },

  activeCategory: {
    backgroundColor: '#15803d',
    borderColor: '#15803d'
  },

  categoryText: {
    color: '#14532d',
    fontWeight: 'bold',
    fontSize: 13
  },

  grid: {
    flexDirection: 'row',
    flexWrap: 'wrap',
    justifyContent: 'space-between'
  },

  shopInfo: {
    backgroundColor: '#dcfce7',
    padding: 20,
    borderRadius: 18,
    marginTop: 10
  },

  primary: {
    backgroundColor: '#15803d',
    padding: 17,
    borderRadius: 13,
    marginTop: 20
  },

  white: {
    color: 'white',
    fontSize: 16,
    fontWeight: 'bold',
    textAlign: 'center'
  },

  secondary: {
    padding: 20
  },

  link: {
    color: '#15803d',
    fontWeight: 'bold',
    textAlign: 'center'
  },

  empty: {
    padding: 25,
    alignItems: 'center',
    marginTop: 25
  },

  panel: {
    backgroundColor: 'white',
    borderRadius: 20,
    padding: 20,
    marginTop: 15,
    width: '100%'
  },

  label: {
    fontWeight: 'bold',
    color: '#14532d',
    marginTop: 12,
    marginBottom: 8
  },

  input: {
    backgroundColor: '#f8fafc',
    borderWidth: 1,
    borderColor: '#d1d5db',
    borderRadius: 10,
    padding: 13,
    fontSize: 15
  },

  payment: {
    backgroundColor: '#dcfce7',
    padding: 15,
    borderRadius: 10
  },

  paymentText: {
    color: '#14532d',
    fontWeight: 'bold'
  },

  orderRow: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: 12,
    borderBottomWidth: 1,
    borderColor: '#e2e8f0'
  },

  orderPrice: {
    color: '#dc2626',
    fontWeight: 'bold',
    marginLeft: 8
  },

  line: {
    fontSize: 15,
    color: '#475569',
    marginVertical: 10
  },

  total: {
    color: '#dc2626',
    fontSize: 27,
    fontWeight: 'bold',
    marginTop: 15
  },

  error: {
    color: '#dc2626',
    marginTop: 15
  },

  success: {
    fontSize: 25,
    fontWeight: 'bold',
    color: '#15803d',
    marginVertical: 20,
    textAlign: 'center'
  },

  successNote: {
    color: '#15803d',
    fontWeight: 'bold',
    marginTop: 15
  },

  footer: {
    flexDirection: 'row',
    backgroundColor: 'white',
    borderTopWidth: 1,
    borderColor: '#e2e8f0',
    paddingVertical: 12
  },

  tab: {
    flex: 1,
    alignItems: 'center'
  },

  tabText: {
    color: '#166534',
    fontWeight: 'bold',
    marginTop: 4
  }
});
```

products.js

Lưu trữ dữ liệu danh sách sản phẩm đồ gia dụng.

Cung cấp mã sản phẩm, tên, hình ảnh, giá và mô tả.

Cung cấp dữ liệu cho màn hình danh sách và chi tiết sản phẩm.

Giúp tách riêng dữ liệu khỏi giao diện.

```
export const products = [
  {
    id: 1,
    name: 'Nồi cơm điện',
    price: 890000,
    icon: '🍚',
    category: 'Nhà bếp',
    description: 'Nồi cơm điện dung tích 1.8 lít, nấu cơm nhanh, giữ ấm lâu, phù hợp cho gia đình.'
  },
  {
    id: 2,
    name: 'Chảo chống dính',
    price: 250000,
    icon: '🍳',
    category: 'Nhà bếp',
    description: 'Chảo chống dính cao cấp, dễ vệ sinh, giúp chế biến món ăn tiện lợi.'
  },
  {
    id: 3,
    name: 'Ấm siêu tốc',
    price: 350000,
    icon: '🫖',
    category: 'Nhà bếp',
    description: 'Ấm đun nước dung tích 1.7 lít, tự động ngắt điện khi nước sôi.'
  },
  {
    id: 4,
    name: 'Máy xay sinh tố',
    price: 690000,
    icon: '🥤',
    category: 'Nhà bếp',
    description: 'Máy xay đa năng, lưỡi dao inox, phù hợp xay trái cây và rau củ.'
  },
  {
    id: 5,
    name: 'Nồi chiên không dầu',
    price: 1590000,
    icon: '🍲',
    category: 'Nhà bếp',
    description: 'Dung tích 5 lít, hỗ trợ chế biến thực phẩm với ít dầu mỡ.'
  },
  {
    id: 6,
    name: 'Quạt điện',
    price: 450000,
    icon: '🌀',
    category: 'Điện gia dụng',
    description: 'Quạt điện có 3 mức tốc độ, vận hành êm ái và tiết kiệm điện.'
  },
  {
    id: 7,
    name: 'Máy hút bụi',
    price: 1290000,
    icon: '🧹',
    category: 'Vệ sinh nhà cửa',
    description: 'Máy hút bụi có lực hút mạnh, thiết kế nhỏ gọn và dễ sử dụng.'
  },
  {
    id: 8,
    name: 'Bàn ủi hơi nước',
    price: 390000,
    icon: '👕',
    category: 'Điện gia dụng',
    description: 'Bàn ủi hơi nước giúp làm phẳng quần áo nhanh chóng và tiện lợi.'
  }
];

export const money = value =>
  value.toLocaleString('vi-VN') + ' đ';
```

ProductCard.js

Hiển thị hình ảnh, tên và giá sản phẩm.

Thiết kế sản phẩm dưới dạng thẻ.

Cho phép người dùng chọn sản phẩm.

Hỗ trợ chuyển đến màn hình chi tiết sản phẩm.

Tái sử dụng giao diện cho nhiều sản phẩm khác nhau.

```
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet
} from 'react-native';

import { money } from './products';

export default function ProductCard({ product, onPress }) {
  return (
    <TouchableOpacity style={s.card} onPress={onPress}>
      <View style={s.image}>
        <Text style={s.icon}>{product.icon}</Text>
      </View>

      <Text style={s.category}>{product.category}</Text>
      <Text style={s.name}>{product.name}</Text>
      <Text style={s.star}>★★★★★</Text>
      <Text style={s.price}>{money(product.price)}</Text>

      <View style={s.button}>
        <Text style={s.white}>Xem chi tiết</Text>
      </View>
    </TouchableOpacity>
  );
}

const s = StyleSheet.create({
  card: {
    width: '48%',
    backgroundColor: '#ffffff',
    borderRadius: 18,
    padding: 12,
    marginBottom: 15,
    elevation: 4
  },

  image: {
    height: 115,
    backgroundColor: '#dcfce7',
    borderRadius: 12,
    justifyContent: 'center',
    alignItems: 'center'
  },

  icon: {
    fontSize: 60
  },

  category: {
    fontSize: 11,
    color: '#15803d',
    marginTop: 10
  },

  name: {
    fontSize: 15,
    fontWeight: 'bold',
    color: '#14532d',
    marginTop: 5,
    minHeight: 40
  },

  star: {
    color: '#eab308',
    fontSize: 15
  },

  price: {
    color: '#dc2626',
    fontWeight: 'bold',
    fontSize: 16,
    marginVertical: 10
  },

  button: {
    backgroundColor: '#15803d',
    padding: 10,
    borderRadius: 10
  },

  white: {
    color: 'white',
    textAlign: 'center',
    fontWeight: 'bold'
  }
});
```

ProductDetail.js

Hiển thị thông tin chi tiết của sản phẩm.

Hiển thị hình ảnh, tên, giá và nội dung mô tả.

Cho phép người dùng thêm sản phẩm vào giỏ hàng.

Truyền thông tin sản phẩm đến Redux Store.

Hỗ trợ người dùng lựa chọn sản phẩm trước khi mua.

```
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet
} from 'react-native';

import { useDispatch } from 'react-redux';
import { addToCart } from './store';
import { money } from './products';

export default function ProductDetail({
  product,
  onCart,
  onBack
}) {
  const dispatch = useDispatch();

  return (
    <View style={s.container}>
      <View style={s.image}>
        <Text style={s.icon}>{product.icon}</Text>
      </View>

      <Text style={s.category}>{product.category}</Text>
      <Text style={s.name}>{product.name}</Text>
      <Text style={s.star}>★★★★★</Text>
      <Text style={s.price}>{money(product.price)}</Text>

      <View style={s.panel}>
        <Text style={s.title}>Thông tin sản phẩm</Text>

        <Text style={s.description}>
          {product.description}
        </Text>

        <Text style={s.info}>✓ Sản phẩm chất lượng</Text>
        <Text style={s.info}>✓ Bảo hành 12 tháng</Text>
        <Text style={s.info}>✓ Miễn phí vận chuyển</Text>
        <Text style={s.info}>✓ Thanh toán khi nhận hàng</Text>
      </View>

      <TouchableOpacity
        style={s.button}
        onPress={() => {
          dispatch(addToCart(product));
          onCart();
        }}
      >
        <Text style={s.white}>🛒 Thêm vào giỏ hàng</Text>
      </TouchableOpacity>

      <TouchableOpacity style={s.back} onPress={onBack}>
        <Text style={s.backText}>Tiếp tục mua sắm</Text>
      </TouchableOpacity>
    </View>
  );
}

const s = StyleSheet.create({
  container: {
    padding: 20
  },

  image: {
    height: 230,
    backgroundColor: '#dcfce7',
    borderRadius: 25,
    justifyContent: 'center',
    alignItems: 'center'
  },

  icon: {
    fontSize: 110
  },

  category: {
    color: '#15803d',
    marginTop: 15,
    fontWeight: 'bold'
  },

  name: {
    fontSize: 27,
    fontWeight: 'bold',
    marginTop: 10,
    color: '#14532d'
  },

  star: {
    color: '#eab308',
    fontSize: 22,
    marginTop: 10
  },

  price: {
    fontSize: 27,
    color: '#dc2626',
    fontWeight: 'bold',
    marginVertical: 15
  },

  panel: {
    backgroundColor: 'white',
    borderRadius: 18,
    padding: 18
  },

  title: {
    fontSize: 19,
    fontWeight: 'bold',
    color: '#14532d'
  },

  description: {
    fontSize: 16,
    color: '#64748b',
    lineHeight: 25,
    marginVertical: 12
  },

  info: {
    color: '#15803d',
    fontSize: 15,
    marginVertical: 6
  },

  button: {
    backgroundColor: '#15803d',
    padding: 17,
    borderRadius: 14,
    marginTop: 22
  },

  white: {
    color: 'white',
    fontWeight: 'bold',
    textAlign: 'center',
    fontSize: 17
  },

  back: {
    padding: 17
  },

  backText: {
    textAlign: 'center',
    color: '#15803d',
    fontWeight: 'bold'
  }
});
```

CartItem.js

Hiển thị từng sản phẩm trong giỏ hàng.

Hiển thị hình ảnh, tên, đơn giá và số lượng.

Cung cấp nút tăng và giảm số lượng.

Cho phép xóa sản phẩm khỏi giỏ hàng.

Cập nhật giao diện khi trạng thái Redux thay đổi.

```
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet
} from 'react-native';

import { useDispatch } from 'react-redux';

import {
  increase,
  decrease,
  removeItem
} from './store';

import { money } from './products';

export default function CartItem({ item }) {
  const dispatch = useDispatch();

  return (
    <View style={s.card}>
      <View style={s.image}>
        <Text style={s.icon}>{item.icon}</Text>
      </View>

      <View style={{ flex: 1 }}>
        <Text style={s.name}>{item.name}</Text>

        <Text style={s.unitPrice}>
          Đơn giá: {money(item.price)}
        </Text>

        <Text style={s.price}>
          {money(item.price * item.quantity)}
        </Text>

        <View style={s.row}>
          <TouchableOpacity
            disabled={item.quantity === 1}
            style={[
              s.button,
              item.quantity === 1 && { opacity: 0.4 }
            ]}
            onPress={() => dispatch(decrease(item.id))}
          >
            <Text style={s.sign}>−</Text>
          </TouchableOpacity>

          <Text style={s.quantity}>{item.quantity}</Text>

          <TouchableOpacity
            style={s.button}
            onPress={() => dispatch(increase(item.id))}
          >
            <Text style={s.sign}>+</Text>
          </TouchableOpacity>

          <TouchableOpacity
            onPress={() => dispatch(removeItem(item.id))}
          >
            <Text style={s.remove}>Xóa</Text>
          </TouchableOpacity>
        </View>
      </View>
    </View>
  );
}

const s = StyleSheet.create({
  card: {
    flexDirection: 'row',
    backgroundColor: 'white',
    padding: 13,
    borderRadius: 16,
    marginBottom: 13,
    alignItems: 'center',
    elevation: 2
  },

  image: {
    width: 80,
    height: 100,
    backgroundColor: '#dcfce7',
    borderRadius: 12,
    alignItems: 'center',
    justifyContent: 'center',
    marginRight: 13
  },

  icon: {
    fontSize: 45
  },

  name: {
    fontSize: 16,
    fontWeight: 'bold',
    color: '#14532d'
  },

  unitPrice: {
    fontSize: 12,
    color: '#64748b',
    marginTop: 5
  },

  price: {
    color: '#dc2626',
    fontWeight: 'bold',
    marginVertical: 9
  },

  row: {
    flexDirection: 'row',
    alignItems: 'center'
  },

  button: {
    backgroundColor: '#15803d',
    width: 30,
    height: 30,
    borderRadius: 8,
    justifyContent: 'center',
    alignItems: 'center'
  },

  sign: {
    color: 'white',
    fontSize: 20
  },

  quantity: {
    marginHorizontal: 13,
    fontWeight: 'bold'
  },

  remove: {
    color: '#dc2626',
    marginLeft: 18,
    fontWeight: 'bold'
  }
});
```

CartBadge.js

Hiển thị biểu tượng giỏ hàng.

Hiển thị tổng số lượng sản phẩm trong giỏ hàng.

Tự động cập nhật khi thêm, giảm hoặc xóa sản phẩm.

Giúp người dùng theo dõi số lượng sản phẩm đã chọn.

```
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet
} from 'react-native';

import { useSelector } from 'react-redux';
import { selectQuantity } from './store';

export default function CartBadge({ onPress }) {
  const quantity = useSelector(selectQuantity);

  return (
    <TouchableOpacity style={s.cart} onPress={onPress}>
      <Text style={s.icon}>🛒</Text>

      <View style={s.badge}>
        <Text style={s.number}>{quantity}</Text>
      </View>
    </TouchableOpacity>
  );
}

const s = StyleSheet.create({
  cart: {
    padding: 10,
    marginRight: 5
  },

  icon: {
    fontSize: 28
  },

  badge: {
    position: 'absolute',
    top: 0,
    right: 0,
    backgroundColor: '#dc2626',
    minWidth: 22,
    height: 22,
    paddingHorizontal: 4,
    borderRadius: 20,
    alignItems: 'center',
    justifyContent: 'center'
  },

  number: {
    color: 'white',
    fontSize: 12,
    fontWeight: 'bold'
  }
});
```

CartSummary.js

Hiển thị thông tin tổng hợp của giỏ hàng.

Tính tổng số lượng sản phẩm.

Tính tổng số tiền cần thanh toán.

Cung cấp chức năng thanh toán giả lập.

Hiển thị thông báo thanh toán thành công.

```
import React from 'react';
import {
  View,
  Text,
  TouchableOpacity,
  StyleSheet
} from 'react-native';

import { useSelector } from 'react-redux';

import {
  selectQuantity,
  selectTotal
} from './store';

import { money } from './products';

export default function CartSummary({ onCheckout }) {
  const quantity = useSelector(selectQuantity);
  const total = useSelector(selectTotal);

  return (
    <View style={s.card}>
      <Text style={s.title}>Tổng đơn hàng</Text>

      <View style={s.row}>
        <Text>Tổng số lượng</Text>
        <Text style={s.bold}>{quantity} sản phẩm</Text>
      </View>

      <View style={s.row}>
        <Text>Tạm tính</Text>
        <Text style={s.bold}>{money(total)}</Text>
      </View>

      <View style={s.row}>
        <Text>Phí vận chuyển</Text>
        <Text style={s.free}>Miễn phí</Text>
      </View>

      <View style={s.divider} />

      <View style={s.row}>
        <Text style={s.bold}>Tổng thanh toán</Text>
        <Text style={s.price}>{money(total)}</Text>
      </View>

      <TouchableOpacity
        disabled={quantity === 0}
        style={[
          s.button,
          quantity === 0 && { opacity: 0.4 }
        ]}
        onPress={onCheckout}
      >
        <Text style={s.white}>Thanh toán ngay</Text>
      </TouchableOpacity>
    </View>
  );
}

const s = StyleSheet.create({
  card: {
    backgroundColor: 'white',
    padding: 20,
    borderRadius: 18,
    marginTop: 10
  },

  title: {
    fontSize: 20,
    fontWeight: 'bold',
    color: '#14532d',
    marginBottom: 15
  },

  row: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginVertical: 10
  },

  bold: {
    fontWeight: 'bold'
  },

  free: {
    color: '#15803d',
    fontWeight: 'bold'
  },

  divider: {
    height: 1,
    backgroundColor: '#e2e8f0',
    marginVertical: 10
  },

  price: {
    fontSize: 19,
    color: '#dc2626',
    fontWeight: 'bold'
  },

  button: {
    backgroundColor: '#15803d',
    padding: 17,
    borderRadius: 12,
    marginTop: 15
  },

  white: {
    color: 'white',
    textAlign: 'center',
    fontWeight: 'bold',
    fontSize: 17
  }
});
```

package.json

Khai báo thông tin ứng dụng.

Quản lý các thư viện và phiên bản phụ thuộc.

Khai báo các thư viện React Native, Redux và React Navigation.

Đảm bảo môi trường cần thiết để chạy ứng dụng.

```
{
  "dependencies": {
    "redux": "5.0.0",
    "react-redux": "^9.1.2",
    "@types/react": "19.0.0",
    "@reduxjs/toolkit": "^2.2.7"
  }
}
```

---

ket qua

<img width="418" height="764" alt="image" src="https://github.com/user-attachments/assets/942e75f5-0039-45cf-85fc-91a9912f5618" />

<img width="420" height="768" alt="image" src="https://github.com/user-attachments/assets/ee555cc5-1ff0-4005-b11a-8873277f923e" />

<img width="419" height="761" alt="image" src="https://github.com/user-attachments/assets/0150122c-7be1-4765-8d91-0a39d04691a0" />

<img width="419" height="773" alt="image" src="https://github.com/user-attachments/assets/46e3557b-d129-4dc3-af87-de58e0b726e0" />
