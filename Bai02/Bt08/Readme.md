link bai tap

https://snack.expo.dev/@doanmainhatanh/travellingapp

## App.js

là tập tin chính của ứng dụng TravellingApp, có vai trò khởi tạo, tổ chức và quản lý toàn bộ hoạt động của ứng dụng.

Khởi tạo ứng dụng: Import các thư viện React Native, Expo và React Navigation.

Quản lý điều hướng: Kết hợp Stack Navigation, Tab Navigation và Drawer Navigation để chuyển đổi giữa các màn hình.

Quản lý dữ liệu: Khởi tạo danh sách 6 địa điểm du lịch và các danh mục.

Quản lý trạng thái: Sử dụng useState và Context API để thêm, xóa và cập nhật danh sách yêu thích.

Tổ chức Component: Tích hợp TravelHeader, DestinationCard, CategoryList, FavoriteCard và ProfileInfo.

Quản lý màn hình: Hiển thị Trang chủ, Yêu thích, Cá nhân, Chi tiết, Giới thiệu, Cài đặt và Liên hệ.

Truyền tham số: Truyền thông tin địa điểm được chọn sang màn hình chi tiết.

Thiết kế giao diện: Sử dụng StyleSheet và Flexbox để định dạng màu sắc, hình ảnh, kích thước và bố cục.

Cập nhật giao diện: Tự động thay đổi nội dung khi người dùng tương tác với ứng dụng.

```
import 'react-native-gesture-handler';
import React, { useState, createContext, useContext } from 'react';
import {
  View,
  Text,
  StyleSheet,
  Image,
  ImageBackground,
  FlatList,
  ScrollView,
  TouchableOpacity,
  StatusBar,
  Switch,
  Alert,
} from 'react-native';

import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { createDrawerNavigator } from '@react-navigation/drawer';
import { GestureHandlerRootView } from 'react-native-gesture-handler';
import { Ionicons } from '@expo/vector-icons';

const Stack = createNativeStackNavigator();
const Tab = createBottomTabNavigator();
const Drawer = createDrawerNavigator();
const TravelContext = createContext();

const GREEN = '#087F8C';

const destinations = [
  {
    id: '1',
    name: 'Vịnh Hạ Long',
    location: 'Quảng Ninh',
    category: 'Biển đảo',
    rating: '4.9',
    price: '2.500.000',
    image: 'https://images.unsplash.com/photo-1528127269322-539801943592?w=900',
    description:
      'Khám phá vẻ đẹp thiên nhiên kỳ vĩ với hàng nghìn đảo đá vôi, làn nước xanh ngọc và những chuyến du thuyền đáng nhớ.',
  },
  {
    id: '2',
    name: 'Phố cổ Hội An',
    location: 'Quảng Nam',
    category: 'Văn hóa',
    rating: '4.8',
    price: '1.800.000',
    image: 'https://images.unsplash.com/photo-1559592413-7cec4d0cae2b?w=900',
    description:
      'Tận hưởng không gian phố cổ yên bình, những chiếc đèn lồng rực rỡ và nét đẹp văn hóa truyền thống Việt Nam.',
  },
  {
    id: '3',
    name: 'Đà Lạt',
    location: 'Lâm Đồng',
    category: 'Nghỉ dưỡng',
    rating: '4.9',
    price: '2.200.000',
    image: 'https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=900',
    description:
      'Thành phố ngàn hoa với khí hậu mát mẻ, rừng thông xanh, những hồ nước thơ mộng và các quán cà phê tuyệt đẹp.',
  },
  {
    id: '4',
    name: 'Sa Pa',
    location: 'Lào Cai',
    category: 'Núi rừng',
    rating: '4.8',
    price: '3.200.000',
    image: 'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=900',
    description:
      'Chinh phục núi rừng Tây Bắc, khám phá ruộng bậc thang và trải nghiệm văn hóa của các dân tộc vùng cao.',
  },
  {
    id: '5',
    name: 'Phú Quốc',
    location: 'Kiên Giang',
    category: 'Biển đảo',
    rating: '4.9',
    price: '4.500.000',
    image: 'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=900',
    description:
      'Thiên đường nghỉ dưỡng với bãi biển cát trắng, nước biển trong xanh và những buổi hoàng hôn lãng mạn.',
  },
  {
    id: '6',
    name: 'Ninh Bình',
    location: 'Ninh Bình',
    category: 'Văn hóa',
    rating: '4.7',
    price: '1.600.000',
    image: 'https://images.unsplash.com/photo-1501785888041-af3ef285b470?w=900',
    description:
      'Khám phá danh thắng Tràng An, những dòng sông uốn lượn, núi đá vôi và các di tích lịch sử nổi tiếng.',
  },
];

const categories = [
  { name: 'Tất cả', icon: 'grid-outline' },
  { name: 'Biển đảo', icon: 'water-outline' },
  { name: 'Núi rừng', icon: 'trail-sign-outline' },
  { name: 'Văn hóa', icon: 'business-outline' },
  { name: 'Nghỉ dưỡng', icon: 'sunny-outline' },
];

// ======================================
// COMPONENT 1: TravelHeader
// ======================================

function TravelHeader({ navigation }) {
  return (
    <View style={styles.header}>
      <TouchableOpacity
        style={styles.menuButton}
        onPress={() => navigation.openDrawer()}
      >
        <Ionicons name="menu" size={27} color={GREEN} />
      </TouchableOpacity>

      <View style={{ flex: 1, marginLeft: 12 }}>
        <Text style={styles.smallText}>Chào mừng bạn đến với</Text>
        <Text style={styles.brand}>TRAVELLING.</Text>
      </View>

      <TouchableOpacity
        style={styles.menuButton}
        onPress={() => navigation.navigate('Cá nhân')}
      >
        <Ionicons
          name="person-circle-outline"
          size={30}
          color={GREEN}
        />
      </TouchableOpacity>
    </View>
  );
}

// ======================================
// COMPONENT 2: DestinationCard
// ======================================

function DestinationCard({ item, onPress }) {
  const { favorites, toggleFavorite } = useContext(TravelContext);

  const isFavorite = favorites.some(
    (destination) => destination.id === item.id
  );

  return (
    <View style={styles.destinationCard}>
      <TouchableOpacity activeOpacity={0.9} onPress={onPress}>
        <ImageBackground
          source={{ uri: item.image }}
          style={styles.destinationImage}
          imageStyle={{ borderTopLeftRadius: 20, borderTopRightRadius: 20 }}
        >
          <View style={styles.ratingBadge}>
            <Ionicons name="star" size={15} color="#F59E0B" />
            <Text style={styles.ratingText}>{item.rating}</Text>
          </View>
        </ImageBackground>
      </TouchableOpacity>

      <TouchableOpacity
        style={styles.heartButton}
        onPress={() => toggleFavorite(item)}
      >
        <Ionicons
          name={isFavorite ? 'heart' : 'heart-outline'}
          size={25}
          color={isFavorite ? '#EF4444' : GREEN}
        />
      </TouchableOpacity>

      <TouchableOpacity
        style={styles.cardContent}
        onPress={onPress}
      >
        <Text style={styles.destinationName}>{item.name}</Text>

        <View style={styles.locationRow}>
          <Ionicons name="location-outline" size={17} color={GREEN} />
          <Text style={styles.locationText}>{item.location}</Text>
        </View>

        <View style={styles.priceRow}>
          <View>
            <Text style={styles.smallText}>Chi phí tham khảo</Text>
            <Text style={styles.price}>{item.price} đ</Text>
          </View>

          <View style={styles.arrowButton}>
            <Ionicons name="arrow-forward" size={20} color="#fff" />
          </View>
        </View>
      </TouchableOpacity>
    </View>
  );
}

// ======================================
// COMPONENT 3: CategoryList
// ======================================

function CategoryList({ selected, onSelect }) {
  return (
    <ScrollView
      horizontal
      showsHorizontalScrollIndicator={false}
      contentContainerStyle={styles.categoryContainer}
    >
      {categories.map((item) => (
        <TouchableOpacity
          key={item.name}
          onPress={() => onSelect(item.name)}
          style={[
            styles.categoryButton,
            selected === item.name && styles.categoryActive,
          ]}
        >
          <Ionicons
            name={item.icon}
            size={19}
            color={selected === item.name ? '#fff' : GREEN}
          />

          <Text
            style={[
              styles.categoryText,
              selected === item.name && { color: '#fff' },
            ]}
          >
            {item.name}
          </Text>
        </TouchableOpacity>
      ))}
    </ScrollView>
  );
}

// ======================================
// COMPONENT 4: FavoriteCard
// ======================================

function FavoriteCard({ item, navigation }) {
  const { toggleFavorite } = useContext(TravelContext);

  return (
    <View style={styles.favoriteCard}>
      <TouchableOpacity
        onPress={() => navigation.navigate('Chi tiết', { item })}
      >
        <Image
          source={{ uri: item.image }}
          style={styles.favoriteImage}
        />
      </TouchableOpacity>

      <TouchableOpacity
        style={{ flex: 1, padding: 12 }}
        onPress={() => navigation.navigate('Chi tiết', { item })}
      >
        <Text style={styles.destinationName}>{item.name}</Text>
        <Text style={styles.locationText}>{item.location}</Text>
        <Text style={styles.price}>{item.price} đ</Text>
      </TouchableOpacity>

      <TouchableOpacity
        style={{ padding: 14 }}
        onPress={() => toggleFavorite(item)}
      >
        <Ionicons name="heart" size={26} color="#EF4444" />
      </TouchableOpacity>
    </View>
  );
}

// ======================================
// COMPONENT 5: ProfileInfo
// ======================================

function ProfileInfo({ icon, label, value }) {
  return (
    <View style={styles.profileInfo}>
      <View style={styles.profileIcon}>
        <Ionicons name={icon} size={23} color={GREEN} />
      </View>

      <View style={{ flex: 1 }}>
        <Text style={styles.smallText}>{label}</Text>
        <Text style={styles.profileValue}>{value}</Text>
      </View>
    </View>
  );
}

// ======================================
// MÀN HÌNH TRANG CHỦ
// ======================================

function HomeScreen({ navigation }) {
  const [selected, setSelected] = useState('Tất cả');

  const filtered =
    selected === 'Tất cả'
      ? destinations
      : destinations.filter(
          (item) => item.category === selected
        );

  return (
    <View style={styles.container}>
      <FlatList
        data={filtered}
        keyExtractor={(item) => item.id}
        showsVerticalScrollIndicator={false}
        contentContainerStyle={{ paddingBottom: 25 }}
        ListHeaderComponent={
          <View>
            <TravelHeader navigation={navigation} />

            <ImageBackground
              source={{
                uri: 'https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1200',
              }}
              style={styles.banner}
              imageStyle={{ borderRadius: 25 }}
            >
              <View style={styles.bannerOverlay}>
                <Text style={styles.bannerLabel}>
                  HÀNH TRÌNH MỚI
                </Text>

                <Text style={styles.bannerTitle}>
                  Khám phá{'\n'}Việt Nam
                </Text>

                <Text style={styles.bannerDescription}>
                  Đi để trải nghiệm, sống để khám phá.
                </Text>

                <TouchableOpacity
                  style={styles.bannerButton}
                  onPress={() => setSelected('Tất cả')}
                >
                  <Text style={styles.bannerButtonText}>
                    Khám phá ngay
                  </Text>

                  <Ionicons
                    name="arrow-forward"
                    size={17}
                    color={GREEN}
                  />
                </TouchableOpacity>
              </View>
            </ImageBackground>

            <Text style={styles.sectionTitle}>Danh mục du lịch</Text>

            <CategoryList
              selected={selected}
              onSelect={setSelected}
            />

            <View style={styles.sectionRow}>
              <Text style={styles.sectionTitle}>
                Điểm đến nổi bật
              </Text>

              <Text style={styles.resultText}>
                {filtered.length} địa điểm
              </Text>
            </View>
          </View>
        }
        renderItem={({ item }) => (
          <DestinationCard
            item={item}
            onPress={() =>
              navigation.navigate('Chi tiết', { item })
            }
          />
        )}
      />
    </View>
  );
}

// ======================================
// MÀN HÌNH CHI TIẾT
// ======================================

function DetailScreen({ route }) {
  const { item } = route.params;
  const { favorites, toggleFavorite } = useContext(TravelContext);

  const isFavorite = favorites.some(
    (destination) => destination.id === item.id
  );

  return (
    <ScrollView style={styles.container}>
      <Image
        source={{ uri: item.image }}
        style={styles.detailImage}
      />

      <View style={styles.detailContent}>
        <Text style={styles.detailCategory}>
          {item.category.toUpperCase()}
        </Text>

        <Text style={styles.detailTitle}>{item.name}</Text>

        <View style={styles.locationRow}>
          <Ionicons name="location" size={21} color={GREEN} />
          <Text style={styles.locationText}>{item.location}</Text>

          <Ionicons
            name="star"
            size={19}
            color="#F59E0B"
            style={{ marginLeft: 20 }}
          />

          <Text style={styles.ratingText}>{item.rating}/5</Text>
        </View>

        <View style={styles.detailStats}>
          <View style={styles.statBox}>
            <Ionicons name="time-outline" size={27} color={GREEN} />
            <Text style={styles.statTitle}>3 ngày</Text>
            <Text style={styles.smallText}>Thời gian</Text>
          </View>

          <View style={styles.statBox}>
            <Ionicons name="people-outline" size={27} color={GREEN} />
            <Text style={styles.statTitle}>2 - 10</Text>
            <Text style={styles.smallText}>Du khách</Text>
          </View>

          <View style={styles.statBox}>
            <Ionicons name="sunny-outline" size={27} color={GREEN} />
            <Text style={styles.statTitle}>Thư giãn</Text>
            <Text style={styles.smallText}>Trải nghiệm</Text>
          </View>
        </View>

        <Text style={styles.detailHeading}>Giới thiệu địa điểm</Text>

        <Text style={styles.description}>{item.description}</Text>

        <Text style={styles.detailHeading}>Chi phí tham khảo</Text>

        <Text style={styles.detailPrice}>{item.price} đ</Text>

        <TouchableOpacity
          style={[
            styles.primaryButton,
            isFavorite && { backgroundColor: '#EF4444' },
          ]}
          onPress={() => toggleFavorite(item)}
        >
          <Ionicons
            name={isFavorite ? 'heart' : 'heart-outline'}
            size={24}
            color="#fff"
          />

          <Text style={styles.primaryButtonText}>
            {isFavorite
              ? 'Xóa khỏi danh sách yêu thích'
              : 'Thêm vào danh sách yêu thích'}
          </Text>
        </TouchableOpacity>
      </View>
    </ScrollView>
  );
}

// ======================================
// MÀN HÌNH YÊU THÍCH
// ======================================

function FavoriteScreen({ navigation }) {
  const { favorites } = useContext(TravelContext);

  return (
    <View style={styles.container}>
      <View style={styles.pageHeader}>
        <Text style={styles.pageTitle}>Yêu thích</Text>

        <Text style={styles.pageSubtitle}>
          Bạn đã lưu {favorites.length} địa điểm du lịch.
        </Text>
      </View>

      <FlatList
        data={favorites}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <FavoriteCard item={item} navigation={navigation} />
        )}
        ListEmptyComponent={
          <View style={styles.emptyContainer}>
            <Ionicons name="heart-outline" size={90} color="#B5D9D9" />

            <Text style={styles.emptyTitle}>
              Chưa có địa điểm yêu thích
            </Text>

            <Text style={styles.emptyText}>
              Hãy lưu những địa điểm bạn muốn khám phá.
            </Text>

            <TouchableOpacity
              style={styles.primaryButton}
              onPress={() => navigation.navigate('Trang chủ')}
            >
              <Text style={styles.primaryButtonText}>
                Khám phá địa điểm
              </Text>
            </TouchableOpacity>
          </View>
        }
      />
    </View>
  );
}

// ======================================
// MÀN HÌNH CÁ NHÂN
// ======================================

function ProfileScreen() {
  const { favorites } = useContext(TravelContext);

  return (
    <ScrollView style={styles.container}>
      <View style={styles.profileBanner}>
        <View style={styles.avatar}>
          <Ionicons name="person" size={65} color={GREEN} />
        </View>

        <Text style={styles.profileName}>Đoàn Mai Nhật Anh</Text>

        <Text style={styles.profileRole}>
          Nhà khám phá Việt Nam
        </Text>

        <View style={styles.memberBadge}>
          <Ionicons name="diamond-outline" size={17} color="#FCD34D" />
          <Text style={{ color: '#fff', fontWeight: 'bold' }}>
            Thành viên Travelling
          </Text>
        </View>
      </View>

      <View style={styles.profileStats}>
        <View style={styles.profileStatItem}>
          <Text style={styles.profileNumber}>6</Text>
          <Text style={styles.smallText}>Điểm đến</Text>
        </View>

        <View style={styles.profileStatItem}>
          <Text style={styles.profileNumber}>{favorites.length}</Text>
          <Text style={styles.smallText}>Yêu thích</Text>
        </View>

        <View style={styles.profileStatItem}>
          <Text style={styles.profileNumber}>5</Text>
          <Text style={styles.smallText}>Danh mục</Text>
        </View>
      </View>

      <Text style={styles.sectionTitle}>Thông tin cá nhân</Text>

      <ProfileInfo
        icon="person-outline"
        label="Họ và tên"
        value="Đoàn Mai Nhật Anh"
      />

      <ProfileInfo
        icon="location-outline"
        label="Quốc gia"
        value="Việt Nam"
      />

      <ProfileInfo
        icon="school-outline"
        label="Vai trò"
        value="Sinh viên - Nhà phát triển"
      />

      <ProfileInfo
        icon="code-slash-outline"
        label="Ứng dụng"
        value="TravellingApp - Bt08"
      />
    </ScrollView>
  );
}

// ======================================
// MÀN HÌNH GIỚI THIỆU
// ======================================

function AboutScreen() {
  return (
    <ScrollView style={styles.container}>
      <View style={styles.infoCard}>
        <Ionicons name="airplane-outline" size={65} color={GREEN} />

        <Text style={styles.pageTitle}>TravellingApp</Text>

        <Text style={styles.description}>
          TravellingApp là ứng dụng khám phá các địa điểm
          du lịch nổi tiếng tại Việt Nam. Người dùng có thể
          xem thông tin địa điểm, phân loại theo danh mục
          và lưu các địa điểm yêu thích.
        </Text>

        <Text style={styles.detailHeading}>Công nghệ sử dụng</Text>

        <Text style={styles.description}>
          React Native, Expo, Stack Navigation, Tab Navigation,
          Drawer Navigation, FlatList, Flexbox, Context API và useState.
        </Text>

        <Text style={styles.detailHeading}>Nhà phát triển</Text>

        <Text style={styles.description}>Đoàn Mai Nhật Anh</Text>

        <Text style={styles.smallText}>Phiên bản 1.0.0</Text>
      </View>
    </ScrollView>
  );
}

// ======================================
// MÀN HÌNH CÀI ĐẶT
// ======================================

function SettingsScreen() {
  const [notifications, setNotifications] = useState(true);
  const [suggestions, setSuggestions] = useState(true);

  return (
    <View style={styles.container}>
      <View style={styles.pageHeader}>
        <Text style={styles.pageTitle}>Cài đặt</Text>
        <Text style={styles.pageSubtitle}>
          Tùy chỉnh trải nghiệm của bạn
        </Text>
      </View>

      <View style={styles.settingRow}>
        <Ionicons name="notifications-outline" size={25} color={GREEN} />

        <Text style={styles.settingText}>Thông báo</Text>

        <Switch
          value={notifications}
          onValueChange={setNotifications}
          trackColor={{ true: '#8BD5C9' }}
          thumbColor={notifications ? GREEN : '#ddd'}
        />
      </View>

      <View style={styles.settingRow}>
        <Ionicons name="compass-outline" size={25} color={GREEN} />

        <Text style={styles.settingText}>Gợi ý du lịch</Text>

        <Switch
          value={suggestions}
          onValueChange={setSuggestions}
          trackColor={{ true: '#8BD5C9' }}
          thumbColor={suggestions ? GREEN : '#ddd'}
        />
      </View>

      <View style={styles.settingRow}>
        <Ionicons name="language-outline" size={25} color={GREEN} />
        <Text style={styles.settingText}>Ngôn ngữ</Text>
        <Text style={styles.smallText}>Tiếng Việt</Text>
      </View>

      <Text style={styles.note}>
        Các tùy chọn cài đặt được mô phỏng trong bài thực hành.
      </Text>
    </View>
  );
}

// ======================================
// MÀN HÌNH LIÊN HỆ
// ======================================

function ContactScreen() {
  return (
    <View style={styles.container}>
      <View style={styles.infoCard}>
        <Ionicons name="headset-outline" size={65} color={GREEN} />

        <Text style={styles.pageTitle}>Liên hệ hỗ trợ</Text>

        <Text style={styles.description}>
          Cảm ơn bạn đã sử dụng ứng dụng TravellingApp.
          Hãy cùng khám phá những địa điểm tuyệt vời tại Việt Nam.
        </Text>

        <ProfileInfo
          icon="person-outline"
          label="Nhà phát triển"
          value="Đoàn Mai Nhật Anh"
        />

        <ProfileInfo
          icon="time-outline"
          label="Thời gian hỗ trợ mô phỏng"
          value="08:00 - 17:00"
        />

        <TouchableOpacity
          style={styles.primaryButton}
          onPress={() =>
            Alert.alert(
              'TravellingApp',
              'Cảm ơn bạn đã quan tâm đến ứng dụng!'
            )
          }
        >
          <Text style={styles.primaryButtonText}>Gửi lời chào</Text>
        </TouchableOpacity>
      </View>
    </View>
  );
}

// ======================================
// TAB NAVIGATION
// ======================================

function MainTabs() {
  const { favorites } = useContext(TravelContext);

  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        headerShown: false,
        tabBarActiveTintColor: GREEN,
        tabBarInactiveTintColor: '#94A3B8',
        tabBarLabelStyle: {
          fontSize: 12,
          fontWeight: 'bold',
          marginBottom: 4,
        },
        tabBarStyle: {
          height: 68,
          paddingTop: 8,
          backgroundColor: '#fff',
          borderTopColor: '#E2E8F0',
        },
        tabBarIcon: ({ focused, color, size }) => {
          let icon;

          if (route.name === 'Trang chủ') {
            icon = focused ? 'home' : 'home-outline';
          } else if (route.name === 'Yêu thích') {
            icon = focused ? 'heart' : 'heart-outline';
          } else {
            icon = focused ? 'person' : 'person-outline';
          }

          return <Ionicons name={icon} size={size} color={color} />;
        },
      })}
    >
      <Tab.Screen name="Trang chủ" component={HomeScreen} />

      <Tab.Screen
        name="Yêu thích"
        component={FavoriteScreen}
        options={{
          tabBarBadge: favorites.length || undefined,
          tabBarBadgeStyle: { backgroundColor: '#EF4444' },
        }}
      />

      <Tab.Screen name="Cá nhân" component={ProfileScreen} />
    </Tab.Navigator>
  );
}

// ======================================
// DRAWER NAVIGATION
// ======================================

function DrawerNavigation() {
  return (
    <Drawer.Navigator
      screenOptions={{
        drawerActiveTintColor: GREEN,
        drawerActiveBackgroundColor: '#DDF3F0',
        drawerInactiveTintColor: '#475569',
        drawerStyle: {
          backgroundColor: '#fff',
          width: 280,
        },
        headerTintColor: GREEN,
        headerTitleStyle: { fontWeight: 'bold' },
        drawerLabelStyle: {
          fontSize: 16,
          fontWeight: '600',
        },
      }}
    >
      <Drawer.Screen
        name="Khám phá"
        component={MainTabs}
        options={{
          headerShown: false,
          drawerIcon: ({ color }) => (
            <Ionicons name="compass-outline" size={24} color={color} />
          ),
        }}
      />

      <Drawer.Screen
        name="Giới thiệu"
        component={AboutScreen}
        options={{
          drawerIcon: ({ color }) => (
            <Ionicons name="information-circle-outline" size={24} color={color} />
          ),
        }}
      />

      <Drawer.Screen
        name="Cài đặt"
        component={SettingsScreen}
        options={{
          drawerIcon: ({ color }) => (
            <Ionicons name="settings-outline" size={24} color={color} />
          ),
        }}
      />

      <Drawer.Screen
        name="Liên hệ"
        component={ContactScreen}
        options={{
          drawerIcon: ({ color }) => (
            <Ionicons name="call-outline" size={24} color={color} />
          ),
        }}
      />
    </Drawer.Navigator>
  );
}

// ======================================
// APP + STACK NAVIGATION
// ======================================

export default function App() {
  const [favorites, setFavorites] = useState([]);

  function toggleFavorite(item) {
    setFavorites((previous) => {
      const exists = previous.some(
        (destination) => destination.id === item.id
      );

      if (exists) {
        return previous.filter(
          (destination) => destination.id !== item.id
        );
      }

      return [...previous, item];
    });
  }

  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <TravelContext.Provider value={{ favorites, toggleFavorite }}>
        <StatusBar barStyle="dark-content" />

        <NavigationContainer>
          <Stack.Navigator>
            <Stack.Screen
              name="Trang chính"
              component={DrawerNavigation}
              options={{ headerShown: false }}
            />

            <Stack.Screen
              name="Chi tiết"
              component={DetailScreen}
              options={{
                title: 'Chi tiết địa điểm',
                headerTintColor: GREEN,
                headerTitleStyle: { fontWeight: 'bold' },
              }}
            />
          </Stack.Navigator>
        </NavigationContainer>
      </TravelContext.Provider>
    </GestureHandlerRootView>
  );
}

// ======================================
// CSS - STYLE SHEET
// ======================================

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F4F8F8',
  },
  header: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingHorizontal: 20,
    paddingTop: 55,
    paddingBottom: 20,
  },
  menuButton: {
    width: 46,
    height: 46,
    borderRadius: 15,
    backgroundColor: '#fff',
    justifyContent: 'center',
    alignItems: 'center',
  },
  smallText: {
    fontSize: 12,
    color: '#64748B',
    lineHeight: 19,
  },
  brand: {
    color: GREEN,
    fontSize: 24,
    fontWeight: '900',
    letterSpacing: 1,
  },
  banner: {
    height: 260,
    marginHorizontal: 20,
    borderRadius: 25,
    overflow: 'hidden',
  },
  bannerOverlay: {
    flex: 1,
    backgroundColor: 'rgba(0,40,40,0.43)',
    padding: 24,
    justifyContent: 'center',
  },
  bannerLabel: {
    color: '#A7F3D0',
    fontSize: 12,
    fontWeight: 'bold',
    letterSpacing: 3,
  },
  bannerTitle: {
    color: '#fff',
    fontSize: 38,
    fontWeight: '900',
    marginVertical: 8,
  },
  bannerDescription: {
    color: '#fff',
    fontSize: 14,
    marginBottom: 15,
  },
  bannerButton: {
    backgroundColor: '#fff',
    padding: 12,
    borderRadius: 12,
    flexDirection: 'row',
    alignItems: 'center',
    alignSelf: 'flex-start',
    gap: 10,
  },
  bannerButtonText: {
    color: GREEN,
    fontWeight: 'bold',
  },
  sectionTitle: {
    fontSize: 21,
    color: '#163B40',
    fontWeight: '800',
    marginHorizontal: 20,
    marginTop: 24,
    marginBottom: 15,
  },
  categoryContainer: {
    paddingHorizontal: 20,
    gap: 10,
  },
  categoryButton: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#fff',
    paddingHorizontal: 16,
    paddingVertical: 13,
    borderRadius: 14,
    gap: 7,
  },
  categoryActive: {
    backgroundColor: GREEN,
  },
  categoryText: {
    fontWeight: '600',
    color: GREEN,
  },
  sectionRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  resultText: {
    color: GREEN,
    fontSize: 12,
    marginRight: 20,
    marginTop: 10,
  },
  destinationCard: {
    backgroundColor: '#fff',
    marginHorizontal: 20,
    marginBottom: 20,
    borderRadius: 20,
    elevation: 3,
    shadowColor: '#123',
    shadowOpacity: 0.08,
    shadowRadius: 10,
    shadowOffset: { width: 0, height: 3 },
  },
  destinationImage: {
    height: 205,
    padding: 15,
  },
  ratingBadge: {
    flexDirection: 'row',
    alignItems: 'center',
    alignSelf: 'flex-start',
    backgroundColor: '#fff',
    borderRadius: 10,
    padding: 8,
    gap: 5,
  },
  ratingText: {
    fontWeight: 'bold',
    color: '#334155',
    marginLeft: 3,
  },
  heartButton: {
    position: 'absolute',
    right: 15,
    top: 15,
    width: 43,
    height: 43,
    backgroundColor: '#fff',
    borderRadius: 15,
    justifyContent: 'center',
    alignItems: 'center',
  },
  cardContent: {
    padding: 17,
  },
  destinationName: {
    fontSize: 21,
    color: '#163B40',
    fontWeight: '800',
  },
  locationRow: {
    flexDirection: 'row',
    alignItems: 'center',
    marginVertical: 8,
  },
  locationText: {
    fontSize: 14,
    color: '#64748B',
    marginLeft: 4,
  },
  priceRow: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    marginTop: 8,
  },
  price: {
    color: GREEN,
    fontWeight: 'bold',
    fontSize: 19,
  },
  arrowButton: {
    width: 43,
    height: 43,
    backgroundColor: GREEN,
    borderRadius: 13,
    alignItems: 'center',
    justifyContent: 'center',
  },
  detailImage: {
    width: '100%',
    height: 300,
  },
  detailContent: {
    backgroundColor: '#fff',
    borderTopLeftRadius: 28,
    borderTopRightRadius: 28,
    marginTop: -25,
    padding: 24,
  },
  detailCategory: {
    fontSize: 12,
    color: GREEN,
    fontWeight: 'bold',
    letterSpacing: 2,
  },
  detailTitle: {
    fontSize: 34,
    fontWeight: '900',
    color: '#163B40',
    marginTop: 8,
  },
  detailStats: {
    flexDirection: 'row',
    gap: 10,
    marginVertical: 20,
  },
  statBox: {
    flex: 1,
    paddingVertical: 17,
    borderRadius: 15,
    alignItems: 'center',
    backgroundColor: '#EAF5F4',
  },
  statTitle: {
    fontSize: 15,
    fontWeight: 'bold',
    color: '#163B40',
    marginTop: 8,
  },
  detailHeading: {
    fontSize: 20,
    fontWeight: 'bold',
    color: '#163B40',
    marginVertical: 12,
  },
  description: {
    fontSize: 16,
    lineHeight: 27,
    color: '#475569',
    marginVertical: 10,
  },
  detailPrice: {
    color: GREEN,
    fontSize: 30,
    fontWeight: '900',
  },
  primaryButton: {
    backgroundColor: GREEN,
    paddingVertical: 17,
    paddingHorizontal: 18,
    borderRadius: 15,
    flexDirection: 'row',
    justifyContent: 'center',
    alignItems: 'center',
    gap: 10,
    marginVertical: 20,
  },
  primaryButtonText: {
    color: '#fff',
    fontSize: 15,
    fontWeight: 'bold',
    flexShrink: 1,
  },
  pageHeader: {
    paddingHorizontal: 20,
    paddingTop: 60,
    paddingBottom: 25,
  },
  pageTitle: {
    color: '#163B40',
    fontSize: 32,
    fontWeight: '900',
    marginVertical: 10,
  },
  pageSubtitle: {
    color: '#64748B',
    fontSize: 15,
  },
  favoriteCard: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#fff',
    borderRadius: 18,
    marginHorizontal: 20,
    marginBottom: 15,
    overflow: 'hidden',
  },
  favoriteImage: {
    width: 105,
    height: 120,
  },
  emptyContainer: {
    alignItems: 'center',
    padding: 30,
    marginTop: 45,
  },
  emptyTitle: {
    color: '#163B40',
    fontSize: 20,
    fontWeight: 'bold',
    marginTop: 20,
    textAlign: 'center',
  },
  emptyText: {
    color: '#64748B',
    fontSize: 15,
    textAlign: 'center',
    lineHeight: 24,
    marginTop: 10,
  },
  profileBanner: {
    backgroundColor: GREEN,
    paddingTop: 65,
    paddingBottom: 45,
    alignItems: 'center',
    borderBottomLeftRadius: 35,
    borderBottomRightRadius: 35,
  },
  avatar: {
    backgroundColor: '#fff',
    width: 110,
    height: 110,
    borderRadius: 55,
    alignItems: 'center',
    justifyContent: 'center',
    borderWidth: 5,
    borderColor: '#9DD9D5',
  },
  profileName: {
    color: '#fff',
    fontSize: 25,
    fontWeight: 'bold',
    marginTop: 20,
  },
  profileRole: {
    color: '#D1FAE5',
    fontSize: 15,
    marginTop: 6,
  },
  memberBadge: {
    flexDirection: 'row',
    gap: 8,
    backgroundColor: 'rgba(255,255,255,0.2)',
    padding: 10,
    borderRadius: 20,
    marginTop: 15,
  },
  profileStats: {
    flexDirection: 'row',
    marginHorizontal: 20,
    backgroundColor: '#fff',
    borderRadius: 20,
    marginTop: -20,
    padding: 20,
  },
  profileStatItem: {
    flex: 1,
    alignItems: 'center',
  },
  profileNumber: {
    fontSize: 28,
    fontWeight: '900',
    color: GREEN,
  },
  profileInfo: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 16,
    marginHorizontal: 20,
    marginBottom: 12,
    borderRadius: 16,
    backgroundColor: '#fff',
  },
  profileIcon: {
    width: 48,
    height: 48,
    borderRadius: 14,
    backgroundColor: '#E5F5F2',
    justifyContent: 'center',
    alignItems: 'center',
    marginRight: 15,
  },
  profileValue: {
    fontSize: 16,
    color: '#163B40',
    fontWeight: '600',
  },
  infoCard: {
    margin: 20,
    padding: 24,
    borderRadius: 22,
    backgroundColor: '#fff',
  },
  settingRow: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#fff',
    marginHorizontal: 20,
    marginBottom: 15,
    padding: 18,
    borderRadius: 16,
  },
  settingText: {
    flex: 1,
    marginLeft: 15,
    color: '#163B40',
    fontSize: 16,
    fontWeight: '600',
  },
  note: {
    margin: 20,
    color: '#64748B',
    fontSize: 13,
    lineHeight: 21,
  },
});
```

### 1. TravelHeader

- Hiển thị tên và thương hiệu ứng dụng TravellingApp.
- Cung cấp nút mở menu Drawer Navigation.
- Cho phép chuyển nhanh đến màn hình cá nhân.

```
function TravelHeader({ navigation }) {
  return (
    <View style={styles.header}>
      <TouchableOpacity
        style={styles.menuButton}
        onPress={() => navigation.openDrawer()}
      >
        <Ionicons name="menu" size={27} color={GREEN} />
      </TouchableOpacity>

      <View style={{ flex: 1, marginLeft: 12 }}>
        <Text style={styles.smallText}>
          Chào mừng bạn đến với
        </Text>

        <Text style={styles.brand}>
          TRAVELLING.
        </Text>
      </View>

      <TouchableOpacity
        style={styles.menuButton}
        onPress={() => navigation.navigate('Cá nhân')}
      >
        <Ionicons
          name="person-circle-outline"
          size={30}
          color={GREEN}
        />
      </TouchableOpacity>
    </View>
  );
}
```

### 2. DestinationCard

- Hiển thị hình ảnh, tên, vị trí, đánh giá và chi phí của địa điểm du lịch.
- Cho phép người dùng thêm hoặc xóa địa điểm yêu thích.
- Chuyển đến màn hình chi tiết bằng Stack Navigation.

```
function DestinationCard({ item, onPress }) {
  const { favorites, toggleFavorite } =
    useContext(TravelContext);

  const isFavorite = favorites.some(
    (destination) => destination.id === item.id
  );

  return (
    <View style={styles.destinationCard}>
      <TouchableOpacity
        activeOpacity={0.9}
        onPress={onPress}
      >
        <ImageBackground
          source={{ uri: item.image }}
          style={styles.destinationImage}
          imageStyle={{
            borderTopLeftRadius: 20,
            borderTopRightRadius: 20,
          }}
        >
          <View style={styles.ratingBadge}>
            <Ionicons
              name="star"
              size={15}
              color="#F59E0B"
            />

            <Text style={styles.ratingText}>
              {item.rating}
            </Text>
          </View>
        </ImageBackground>
      </TouchableOpacity>

      <TouchableOpacity
        style={styles.heartButton}
        onPress={() => toggleFavorite(item)}
      >
        <Ionicons
          name={isFavorite ? 'heart' : 'heart-outline'}
          size={25}
          color={isFavorite ? '#EF4444' : GREEN}
        />
      </TouchableOpacity>

      <TouchableOpacity
        style={styles.cardContent}
        onPress={onPress}
      >
        <Text style={styles.destinationName}>
          {item.name}
        </Text>

        <View style={styles.locationRow}>
          <Ionicons
            name="location-outline"
            size={17}
            color={GREEN}
          />

          <Text style={styles.locationText}>
            {item.location}
          </Text>
        </View>

        <View style={styles.priceRow}>
          <View>
            <Text style={styles.smallText}>
              Chi phí tham khảo
            </Text>

            <Text style={styles.price}>
              {item.price} đ
            </Text>
          </View>

          <View style={styles.arrowButton}>
            <Ionicons
              name="arrow-forward"
              size={20}
              color="#fff"
            />
          </View>
        </View>
      </TouchableOpacity>
    </View>
  );
}
```

### 3. CategoryList

- Hiển thị các danh mục: Tất cả, Biển đảo, Núi rừng, Văn hóa và Nghỉ dưỡng.
- Lọc danh sách địa điểm theo danh mục được chọn.
- Thay đổi màu nền và biểu tượng khi người dùng lựa chọn danh mục.

```
function CategoryList({ selected, onSelect }) {
  return (
    <ScrollView
      horizontal
      showsHorizontalScrollIndicator={false}
      contentContainerStyle={styles.categoryContainer}
    >
      {categories.map((item) => (
        <TouchableOpacity
          key={item.name}
          onPress={() => onSelect(item.name)}
          style={[
            styles.categoryButton,
            selected === item.name &&
              styles.categoryActive,
          ]}
        >
          <Ionicons
            name={item.icon}
            size={19}
            color={
              selected === item.name
                ? '#fff'
                : GREEN
            }
          />

          <Text
            style={[
              styles.categoryText,
              selected === item.name && {
                color: '#fff',
              },
            ]}
          >
            {item.name}
          </Text>
        </TouchableOpacity>
      ))}
    </ScrollView>
  );
}
```

### 4. FavoriteCard

- Hiển thị thông tin các địa điểm đã được lưu vào danh sách yêu thích.
- Cho phép xem chi tiết địa điểm.
- Cho phép xóa địa điểm khỏi danh sách yêu thích.
- Tự động cập nhật giao diện khi danh sách thay đổi.

```
function FavoriteCard({ item, navigation }) {
  const { toggleFavorite } =
    useContext(TravelContext);

  return (
    <View style={styles.favoriteCard}>
      <TouchableOpacity
        onPress={() =>
          navigation.navigate('Chi tiết', { item })
        }
      >
        <Image
          source={{ uri: item.image }}
          style={styles.favoriteImage}
        />
      </TouchableOpacity>

      <TouchableOpacity
        style={{ flex: 1, padding: 12 }}
        onPress={() =>
          navigation.navigate('Chi tiết', { item })
        }
      >
        <Text style={styles.destinationName}>
          {item.name}
        </Text>

        <Text style={styles.locationText}>
          {item.location}
        </Text>

        <Text style={styles.price}>
          {item.price} đ
        </Text>
      </TouchableOpacity>

      <TouchableOpacity
        style={{ padding: 14 }}
        onPress={() => toggleFavorite(item)}
      >
        <Ionicons
          name="heart"
          size={26}
          color="#EF4444"
        />
      </TouchableOpacity>
    </View>
  );
}
```

### 5. ProfileInfo

- Hiển thị thông tin cá nhân của người dùng.
- Sử dụng props để truyền biểu tượng, tiêu đề và nội dung.
- Giúp tái sử dụng giao diện, hạn chế trùng lặp mã nguồn.
- Hiển thị thông tin nhà phát triển Đoàn Mai Nhật Anh.

```
function ProfileInfo({ icon, label, value }) {
  return (
    <View style={styles.profileInfo}>
      <View style={styles.profileIcon}>
        <Ionicons
          name={icon}
          size={23}
          color={GREEN}
        />
      </View>

      <View style={{ flex: 1 }}>
        <Text style={styles.smallText}>
          {label}
        </Text>

        <Text style={styles.profileValue}>
          {value}
        </Text>
      </View>
    </View>
  );
}
```

ket qua

<img width="419" height="761" alt="image" src="https://github.com/user-attachments/assets/162b123b-76c3-46b7-a4ec-43fa76502c3e" />

<img width="417" height="767" alt="image" src="https://github.com/user-attachments/assets/7efe0cde-ecc4-4604-8d30-4dfc70fe2374" />

<img width="424" height="762" alt="image" src="https://github.com/user-attachments/assets/26891976-58f3-4ada-be0b-aada7d80eca4" />
