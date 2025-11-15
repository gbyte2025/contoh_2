<script>
	// dummy data
	const categories = [
		{ name: "Elektronik", icon: "💡" },
		{ name: "Pakaian", icon: "👕" },
		{ name: "Tas", icon: "👜" },
		{ name: "Rumah & Dapur", icon: "🏠" },
		{ name: "Kecantikan", icon: "💄" },
		{ name: "Lainnya", icon: "📦" }
	];

	const products = [
		{
			name: "Nama Produk 1",
			price: 100000,
			img: "https://via.placeholder.com/150"
		},
		{
			name: "Nama Produk 2",
			price: 100000,
			img: "https://via.placeholder.com/150"
		},
		{
			name: "Nama Produk 3",
			price: 150000,
			img: "https://via.placeholder.com/150"
		},
		{
			name: "Nama Produk 4",
			price: 120000,
			img: "https://via.placeholder.com/150"
		}
	];
</script>

<!-- ================= NAVBAR ================= -->
<nav class="flex justify-between items-center py-4 px-5 shadow-sm bg-white">
	<div class="text-green-600 font-bold text-xl">LOGO</div>

	<div class="hidden md:flex gap-6 text-gray-700">
		<a href="#" class="hover:text-green-600">Toko</a>
		<a href="#" class="hover:text-green-600">Produk Baru</a>
		<a href="#" class="hover:text-green-600">Diskon</a>
		<a href="#" class="hover:text-green-600">Tentang Kami</a>
	</div>

	<div class="flex items-center gap-4 text-gray-600">
		<button>🔍</button>
		<button>🛒</button>
	</div>
</nav>

<!-- ================= HERO SECTION ================= -->
<section class="relative w-full bg-gray-100">
	<img
		src="https://images.unsplash.com/photo-1544441893-675973e31985?q=80&w=1000"
		alt="banner"
		class="w-full h-52 md:h-72 object-cover"
	/>

	<div class="absolute inset-0 flex flex-col justify-center px-6 md:px-20">
		<h1 class="text-2xl md:text-4xl font-bold text-gray-900">Diskon Akhir Tahun! Yahuu!</h1>
		<button class="mt-3 bg-green-600 text-white px-5 py-2 rounded-lg w-fit">
			BELANJA SEKARANG
		</button>
	</div>
</section>

<!-- ================= CATEGORY SECTION ================= -->
<section class="px-6 md:px-20 mt-6">
	<h2 class="font-semibold text-lg mb-3">Jelajahi Kategori</h2>

	<div class="flex gap-4 overflow-x-auto pb-2">
		{#each categories as c}
			<div class="min-w-[80px] flex flex-col items-center gap-2 border rounded-lg p-3">
				<div class="text-3xl">{c.icon}</div>
				<p class="text-sm text-gray-700">{c.name}</p>
			</div>
		{/each}
	</div>
</section>

<!-- ================= PRODUCT SECTION ================= -->
<section class="px-6 md:px-20 mt-8 mb-10">
	<h2 class="font-semibold text-lg mb-4">Produk Pilihan Kami</h2>

	<!-- Grid mobile → 2 column, desktop → 4 column -->
	<div class="grid grid-cols-2 md:grid-cols-4 gap-4">
		{#each products as p}
			<div class="bg-white p-3 rounded-lg shadow-sm border">
				<img src={p.img} alt={p.name} class="w-full h-28 object-cover rounded-lg" />

				<p class="mt-2 font-semibold text-gray-800">{p.name}</p>
				<p class="text-sm text-gray-500">Rp {p.price.toLocaleString("id-ID")}</p>

				<button class="mt-3 w-full bg-green-600 text-white py-2 rounded-lg text-sm">
					Tambah Keranjang
				</button>
			</div>
		{/each}
	</div>
</section>

<!-- ================= FOOTER ================= -->
<footer class="bg-gray-100 py-8 px-6 md:px-20 text-sm text-gray-600">
	<div class="grid grid-cols-2 md:grid-cols-4 gap-6">
		<div>
			<h3 class="font-semibold mb-2">Tentang Kami</h3>
			<p>Info perusahaan</p>
		</div>

		<div>
			<h3 class="font-semibold mb-2">Bantuan</h3>
			<p>FAQ</p>
		</div>

		<div>
			<h3 class="font-semibold mb-2">Komunitas</h3>
			<p>Forum pengguna</p>
		</div>

		<div>
			<h3 class="font-semibold mb-2">Ikuti Kami</h3>
			<div class="flex gap-3 text-lg">📘 🐦 📸</div>
		</div>
	</div>

	<p class="mt-6 text-center text-xs text-gray-500">
		Copyright © 2025 – Semua Hak Dilindungi
	</p>
</footer>
