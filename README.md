# thuc-don
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thực Đơn Tương Tác - Phân Tích Cost & Công Thức</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Be Vietnam Pro', sans-serif;
            scroll-behavior: smooth;
        }
        .modal-content::-webkit-scrollbar { width: 8px; }
        .modal-content::-webkit-scrollbar-track { background: #f1f1f1; border-radius: 10px; }
        .modal-content::-webkit-scrollbar-thumb { background: #a5b4fc; border-radius: 10px; }
        .modal-content::-webkit-scrollbar-thumb:hover { background: #818cf8; }
        .drink-card { transition: transform 0.3s ease, box-shadow 0.3s ease; }
        .drink-card:hover { transform: translateY(-8px); box-shadow: 0 10px 20px rgba(0,0,0,0.1), 0 6px 6px rgba(0,0,0,0.1); }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <div class="container mx-auto px-4 py-8 md:py-12">
        <header class="text-center mb-12">
            <h1 class="text-4xl md:text-5xl font-bold text-indigo-700">Thực Đơn Sáng Tạo</h1>
            <p class="text-lg text-gray-600 mt-3">Tích hợp AI để Phân Tích & Phát Triển Món Mới</p>
        </header>

        <main id="menuContainer">
            <!-- Gemini AI Feature Section -->
            <section id="gemini-feature" class="mb-16 bg-white p-8 rounded-2xl shadow-lg border border-indigo-100">
                <div class="text-center">
                    <h2 class="text-3xl font-bold mb-4 text-indigo-700">✨ Sáng Tạo Công Thức Mới Cùng Gemini</h2>
                    <p class="text-gray-600 mb-6 max-w-2xl mx-auto">Bạn có một nguyên liệu yêu thích? Hãy để AI của chúng tôi biến nó thành một món nước độc đáo và hấp dẫn!</p>
                    <div class="flex flex-col sm:flex-row gap-4 justify-center max-w-lg mx-auto">
                        <input type="text" id="ingredientInput" class="flex-grow px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500" placeholder="Nhập một nguyên liệu (ví dụ: xoài, bạc hà...)">
                        <button id="generateRecipeBtn" class="bg-indigo-600 text-white font-semibold px-6 py-3 rounded-lg shadow-md hover:bg-indigo-700 transition-colors duration-300 flex items-center justify-center">
                            <svg id="generate-icon" xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M11.3 1.046A1 1 0 0112 2v5h4a1 1 0 01.82 1.573l-7 10A1 1 0 018 18v-5H4a1 1 0 01-.82-1.573l7-10a1 1 0 011.12-.38z" clip-rule="evenodd" /></svg>
                            <span id="generate-btn-text">Tạo Công Thức</span>
                            <svg id="loading-spinner" class="animate-spin h-5 w-5 text-white hidden" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                            </svg>
                        </button>
                    </div>
                </div>
            </section>

            <!-- Menu sections -->
            <section id="dau-tam" class="mb-16">
                <h2 class="text-3xl font-bold mb-8 border-l-8 border-purple-500 pl-4 text-purple-800">A. Dòng Dâu Tằm</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8"></div>
            </section>
            <section id="chanh-day" class="mb-16">
                <h2 class="text-3xl font-bold mb-8 border-l-8 border-amber-500 pl-4 text-amber-800">B. Dòng Chanh Dây</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8"></div>
            </section>
            <section id="thao-moc" class="mb-16">
                <h2 class="text-3xl font-bold mb-8 border-l-8 border-teal-500 pl-4 text-teal-800">C. Dòng Thảo Mộc (Atiso)</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8"></div>
            </section>
            <section id="ket-hop" class="mb-16">
                <h2 class="text-3xl font-bold mb-8 border-l-8 border-rose-500 pl-4 text-rose-800">D. Dòng Kết Hợp Đặc Biệt</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8"></div>
            </section>
        </main>

        <footer class="text-center mt-12 py-6 border-t border-gray-300">
            <p class="text-gray-600">&copy; 2025 Your Brand | Menu được thiết kế và phân tích bởi AI</p>
        </footer>
    </div>

    <!-- Main Drink Modal -->
    <div id="drinkModal" class="fixed inset-0 bg-black bg-opacity-70 hidden items-center justify-center p-4 z-50 transition-opacity duration-300">
        <div id="modalContent" class="modal-content bg-white rounded-2xl shadow-2xl w-full max-w-3xl max-h-[90vh] overflow-y-auto transform scale-95 transition-transform duration-300 relative">
            <div class="sticky top-0 bg-white p-6 border-b z-10 rounded-t-2xl">
                 <h2 id="modalName" class="text-3xl font-bold text-gray-900">Tên Món Nước</h2>
                 <button id="closeModal" class="absolute top-4 right-4 text-gray-400 hover:text-gray-800 text-4xl leading-none font-bold">&times;</button>
            </div>
            <div class="p-6 md:p-8">
                <img id="modalImage" src="" alt="Hình ảnh món nước" class="w-full h-64 object-cover rounded-lg mb-6 shadow-md">
                
                <div class="mb-8">
                    <h3 class="font-bold text-xl mb-4 text-indigo-700">Bảng Phân Tích Giá Vốn (Cost)</h3>
                    <div class="overflow-x-auto"><table class="w-full text-left border-collapse"><thead class="bg-indigo-50"><tr><th class="p-3 font-semibold text-sm text-gray-700 border-b">Nguyên Liệu</th><th class="p-3 font-semibold text-sm text-gray-700 border-b text-center">Size S</th><th class="p-3 font-semibold text-sm text-gray-700 border-b text-center">Cost (S)</th><th class="p-3 font-semibold text-sm text-gray-700 border-b text-center">Size M</th><th class="p-3 font-semibold text-sm text-gray-700 border-b text-center">Cost (M)</th></tr></thead><tbody id="modalCostTable"></tbody><tfoot class="font-bold"><tr class="bg-gray-100"><td class="p-3 text-gray-800">TỔNG CỘNG</td><td colspan="2" id="modalTotalCostS" class="p-3 text-indigo-600 text-center text-lg"></td><td colspan="2" id="modalTotalCostM" class="p-3 text-indigo-600 text-center text-lg"></td></tr></tfoot></table></div>
                </div>

                <!-- Gemini Generated Description -->
                <div class="mt-8">
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="font-bold text-xl text-indigo-700">Mô Tả Hấp Dẫn</h3>
                        <button id="generateDescBtn" class="bg-purple-100 text-purple-700 font-semibold px-4 py-2 rounded-lg hover:bg-purple-200 transition-colors duration-300 text-sm flex items-center">
                            ✨ Tạo Mới Với Gemini
                        </button>
                    </div>
                    <div id="descriptionContainer" class="bg-gray-50 p-4 rounded-lg min-h-[80px] text-gray-600 italic transition-all">
                        <p id="drinkDescriptionText">Nhấp vào nút để AI tạo một mô tả lôi cuốn cho món nước này!</p>
                        <div id="desc-loading-spinner" class="flex items-center justify-center hidden">
                            <svg class="animate-spin h-5 w-5 text-purple-600" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"><circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle><path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path></svg>
                            <span class="ml-2">Đang sáng tạo...</span>
                        </div>
                    </div>
                </div>

                <div class="mt-8">
                    <h3 class="font-bold text-xl mb-4 text-indigo-700">Công Thức Pha Chế</h3>
                    <div id="modalInstructions" class="prose max-w-none text-gray-700 space-y-3"></div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Gemini Recipe Modal -->
    <div id="geminiModal" class="fixed inset-0 bg-black bg-opacity-70 hidden items-center justify-center p-4 z-50 transition-opacity duration-300">
        <div class="modal-content bg-white rounded-2xl shadow-2xl w-full max-w-lg max-h-[90vh] overflow-y-auto transform scale-95 transition-transform duration-300 relative">
            <div class="sticky top-0 bg-white p-6 border-b z-10 rounded-t-2xl">
                 <h2 class="text-2xl font-bold text-indigo-700">✨ Gợi Ý Công Thức Từ Gemini</h2>
                 <button id="closeGeminiModal" class="absolute top-4 right-4 text-gray-400 hover:text-gray-800 text-4xl leading-none font-bold">&times;</button>
            </div>
            <div id="geminiModalBody" class="p-6 md:p-8">
                <div id="geminiRecipeContent" class="hidden prose max-w-none">
                     <h3 id="geminiRecipeName" class="text-2xl font-bold text-gray-900 mb-4"></h3>
                     <div class="mb-6">
                         <h4 class="font-semibold text-lg text-gray-800 mb-2">Nguyên Liệu:</h4>
                         <ul id="geminiRecipeIngredients" class="list-disc list-inside text-gray-600 space-y-1"></ul>
                     </div>
                     <div>
                         <h4 class="font-semibold text-lg text-gray-800 mb-2">Các Bước Thực Hiện:</h4>
                         <ol id="geminiRecipeInstructions" class="list-decimal list-inside text-gray-600 space-y-2"></ol>
                     </div>
                </div>
                 <div id="geminiError" class="text-red-500 hidden">
                    <p><strong>Rất tiếc!</strong> Đã có lỗi xảy ra hoặc AI không thể tạo công thức từ nguyên liệu này. Vui lòng thử lại với một nguyên liệu khác.</p>
                </div>
            </div>
        </div>
    </div>

<script>
    const drinksData = [
        { id: 1, category: 'A', name: "Sữa Chua Dâu Tằm", keyIngredients: ['sữa chua', 'dâu tằm', 'sữa đặc'], image: "https://placehold.co/600x400/E9D5FF/8B5CF6?text=S%E1%BB%AFa+Chua+D%C3%A2u+T%E1%BA%B1m", costTable: [{ ingredient: 'Sữa chua không đường', quantityS: '100g', costS: '4.500đ', quantityM: '130g', costM: '5.850đ' },{ ingredient: 'Sữa đặc', quantityS: '20ml', costS: '1.300đ', quantityM: '25ml', costM: '1.650đ' },{ ingredient: 'Mứt dâu tằm', quantityS: '30g', costS: '2.700đ', quantityM: '40g', costM: '3.600đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, muỗng', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '10.300đ', totalCostM: '13.300đ', instructions: `<div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4"><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Sữa chua:</b> 100g</li><li><b>Sữa đặc:</b> 20ml</li><li><b>Mứt dâu tằm:</b> 30g</li><li><b>Đá viên:</b> Đầy ly</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Sữa chua:</b> 130g</li><li><b>Sữa đặc:</b> 25ml</li><li><b>Mứt dâu tằm:</b> 40g</li><li><b>Đá viên:</b> Đầy ly</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện:</p><ol class="list-decimal list-inside space-y-2"><li><b>Lớp đáy:</b> Cho toàn bộ mứt dâu tằm vào đáy ly.</li><li><b>Lớp giữa:</b> Cho đá viên vào đầy ly.</li><li><b>Lớp trên cùng:</b> Trong một ca đong riêng, trộn đều sữa chua và sữa đặc. Rót nhẹ nhàng hỗn hợp này lên trên mặt đá để tạo tầng.</li><li><b>Hoàn thiện:</b> Trang trí với vài quả dâu tằm tươi hoặc lá bạc hà.</li></ol>`},
        { id: 2, category: 'A', name: "Soda Dâu Tằm Mojito", keyIngredients: ['siro dâu tằm', 'soda', 'chanh', 'bạc hà'], image: "https://placehold.co/600x400/FBCFE8/DB2777?text=Soda+D%C3%A2u+T%E1%BA%B1m+Mojito", costTable: [{ ingredient: 'Siro Dâu Tằm', quantityS: '30ml', costS: '2.400đ', quantityM: '40ml', costM: '3.200đ' },{ ingredient: 'Chanh tươi', quantityS: '1/4 quả', costS: '800đ', quantityM: '1/3 quả', costM: '1.000đ' },{ ingredient: 'Lá bạc hà (húng lủi)', quantityS: '5g', costS: '250đ', quantityM: '7g', costM: '350đ' },{ ingredient: 'Soda/7Up', quantityS: '120ml', costS: '4.300đ', quantityM: '180ml', costM: '6.500đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '9.550đ', totalCostM: '13.250đ', instructions: `<div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4"><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Siro Dâu Tằm:</b> 30ml</li><li><b>Chanh tươi:</b> 1/4 quả</li><li><b>Lá bạc hà:</b> 5g</li><li><b>Soda/7Up:</b> 120ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Siro Dâu Tằm:</b> 40ml</li><li><b>Chanh tươi:</b> 1/3 quả</li><li><b>Lá bạc hà:</b> 7g</li><li><b>Soda/7Up:</b> 180ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện:</p><ol class="list-decimal list-inside space-y-2"><li>Cắt chanh thành miếng cau. Cho chanh và lá bạc hà vào ly.</li><li>Dùng chày dầm (muddle) nhẹ nhàng 4-5 lần để tiết ra tinh dầu thơm.</li><li>Cho siro dâu tằm vào ly và khuấy nhẹ.</li><li>Cho đá viên vào đầy ly, sau đó rót soda/7Up lên trên cùng.</li><li>Trang trí bằng một lát chanh và một ngọn bạc hà.</li></ol>`},
        { id: 3, category: 'A', name: "Trà Ô Long Dâu Tằm", keyIngredients: ['trà ô long', 'dâu tằm'], image: "https://placehold.co/600x400/C4B5FD/7C3AED?text=Tr%C3%A0+%C3%94+Long+D%C3%A2u+T%E1%BA%B1m", costTable: [{ ingredient: 'Trà Ô Long', quantityS: '3g', costS: '750đ', quantityM: '4g', costM: '1.000đ' },{ ingredient: 'Siro Dâu Tằm', quantityS: '25ml', costS: '2.000đ', quantityM: '35ml', costM: '2.800đ' },{ ingredient: 'Dâu tằm tươi', quantityS: '20g', costS: '1.600đ', quantityM: '30g', costM: '2.400đ' },{ ingredient: 'Nước đường', quantityS: '15ml', costS: '225đ', quantityM: '20ml', costM: '300đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '6.375đ', totalCostM: '8.700đ', instructions: `<p class="font-semibold">Chuẩn bị cốt trà:</p><p>Ủ 50g trà Ô Long với 1.5 lít nước sôi 90°C trong 10-12 phút. Lọc bỏ bã, thu được nước cốt trà.</p><div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4 mt-4"><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Ô Long:</b> 100ml</li><li><b>Siro Dâu Tằm:</b> 25ml</li><li><b>Dâu tằm tươi:</b> 20g (3-4 quả)</li><li><b>Nước đường:</b> 15ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Ô Long:</b> 130ml</li><li><b>Siro Dâu Tằm:</b> 35ml</li><li><b>Dâu tằm tươi:</b> 30g (5-6 quả)</li><li><b>Nước đường:</b> 20ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện (Dùng bình lắc):</p><ol class="list-decimal list-inside space-y-2"><li>Cho dâu tằm tươi vào bình lắc, dùng chày dầm nhẹ.</li><li>Cho các nguyên liệu còn lại (trừ đá) vào bình.</li><li>Thêm đá viên đầy bình, đậy nắp và lắc mạnh trong 15 giây.</li><li>Đổ toàn bộ ra ly và trang trí thêm vài quả dâu tằm tươi.</li></ol>`},
        { id: 4, category: 'B', name: "Trà Lài Chanh Dây", keyIngredients: ['trà lài', 'chanh dây'], image: "https://placehold.co/600x400/FEF08A/F59E0B?text=Tr%C3%A0+L%C3%A0i+Chanh+D%C3%A2y", costTable: [{ ingredient: 'Trà xanh lài', quantityS: '3g', costS: '600đ', quantityM: '4g', costM: '800đ' },{ ingredient: 'Cốt chanh dây tươi', quantityS: '30ml', costS: '1.800đ', quantityM: '40ml', costM: '2.400đ' },{ ingredient: 'Nước đường', quantityS: '25ml', costS: '375đ', quantityM: '30ml', costM: '450đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '4.575đ', totalCostM: '5.850đ', instructions: `<p class="font-semibold">Chuẩn bị cốt trà:</p><p>Ủ 50g trà lài với 1.5 lít nước sôi 85°C trong 7-8 phút. Lọc bã, làm nguội nhanh.</p><div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4 mt-4"><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Lài:</b> 100ml</li><li><b>Cốt chanh dây:</b> 30ml</li><li><b>Nước đường:</b> 25ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Lài:</b> 130ml</li><li><b>Cốt chanh dây:</b> 40ml</li><li><b>Nước đường:</b> 30ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện (Dùng bình lắc):</p><ol class="list-decimal list-inside space-y-2"><li>Cho tất cả nguyên liệu (trừ đá) vào bình lắc.</li><li>Thêm đá đầy bình, lắc mạnh trong 10-15 giây.</li><li>Đổ ra ly, trang trí bằng nửa quả chanh dây.</li></ol>`},
        { id: 5, category: 'B', name: "Soda Chanh Dây Bạc Hà", keyIngredients: ['chanh dây', 'soda', 'bạc hà'], image: "https://placehold.co/600x400/FDBA74/F97316?text=Soda+Chanh+D%C3%A2y+B%E1%BA%A1c+H%C3%A0", costTable: [{ ingredient: 'Cốt chanh dây tươi', quantityS: '30ml', costS: '1.800đ', quantityM: '40ml', costM: '2.400đ' },{ ingredient: 'Nước đường', quantityS: '15ml', costS: '225đ', quantityM: '20ml', costM: '300đ' },{ ingredient: 'Lá bạc hà', quantityS: '5g', costS: '250đ', quantityM: '7g', costM: '350đ' },{ ingredient: 'Soda/7Up', quantityS: '120ml', costS: '4.300đ', quantityM: '180ml', costM: '6.500đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '8.375đ', totalCostM: '11.750đ', instructions: `<div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4"><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt chanh dây:</b> 30ml</li><li><b>Nước đường:</b> 15ml</li><li><b>Lá bạc hà:</b> 5g</li><li><b>Soda/7Up:</b> 120ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt chanh dây:</b> 40ml</li><li><b>Nước đường:</b> 20ml</li><li><b>Lá bạc hà:</b> 7g</li><li><b>Soda/7Up:</b> 180ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện:</p><ol class="list-decimal list-inside space-y-2"><li>Cho lá bạc hà vào ly và dầm nhẹ.</li><li>Thêm cốt chanh dây, nước đường vào ly và khuấy đều.</li><li>Cho đá viên vào đầy ly, sau đó rót soda/7Up lên trên cùng.</li><li>Trang trí bằng một lát chanh và ngọn bạc hà.</li></ol>`},
        { id: 6, category: 'B', name: "Trà Ô Long Chanh Dây Hạt Chia", keyIngredients: ['trà ô long', 'chanh dây', 'hạt chia'], image: "https://placehold.co/600x400/FDE68A/D97706?text=Tr%C3%A0+%C3%94+Long+Chanh+D%C3%A2y", costTable: [{ ingredient: 'Trà Ô Long', quantityS: '3g', costS: '750đ', quantityM: '4g', costM: '1.000đ' },{ ingredient: 'Cốt chanh dây tươi', quantityS: '30ml', costS: '1.800đ', quantityM: '40ml', costM: '2.400đ' },{ ingredient: 'Nước đường', quantityS: '20ml', costS: '300đ', quantityM: '25ml', costM: '375đ' },{ ingredient: 'Hạt chia (đã nở)', quantityS: '5g', costS: '1.000đ', quantityM: '7g', costM: '1.400đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '5.650đ', totalCostM: '7.375đ', instructions: `<p class="font-semibold">Chuẩn bị:</p><ul class="list-disc list-inside space-y-2"><li>Ủ 50g trà Ô Long với 1.5 lít nước sôi 90°C trong 12 phút để lấy cốt trà.</li><li>Ngâm 10g hạt chia khô với 150ml nước ấm trong 10 phút cho nở hoàn toàn.</li></ul><div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4 mt-4"><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Ô Long:</b> 100ml</li><li><b>Cốt chanh dây:</b> 30ml</li><li><b>Nước đường:</b> 20ml</li><li><b>Hạt chia nở:</b> 1 muỗng (5g)</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Ô Long:</b> 130ml</li><li><b>Cốt chanh dây:</b> 40ml</li><li><b>Nước đường:</b> 25ml</li><li><b>Hạt chia nở:</b> 1.5 muỗng (7g)</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện (Dùng bình lắc):</p><ol class="list-decimal list-inside space-y-2"><li>Cho tất cả nguyên liệu (trừ đá) vào bình lắc.</li><li>Thêm đá đầy bình và lắc mạnh trong 15 giây.</li><li>Đổ ra ly và thưởng thức.</li></ol>`},
        { id: 7, category: 'C', name: "Trà Atiso Lá Dứa Đường Phèn", keyIngredients: ['atiso', 'lá dứa', 'đường phèn'], image: "https://placehold.co/600x400/D1FAE5/059669?text=Tr%C3%A0+Atiso+L%C3%A1+D%E1%BB%A9a", costTable: [{ ingredient: 'Nước cốt trà Atiso', quantityS: '250ml', costS: '~2.000đ', quantityM: '350ml', costM: '~2.800đ' },{ ingredient: 'Đá viên (uống lạnh)', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '3.800đ', totalCostM: '5.000đ', instructions: `<p class="font-semibold">Công thức nấu 1 mẻ trà (khoảng 5 lít):</p><ol class="list-decimal list-inside space-y-2"><li>Dùng 50g bông Atiso khô, 50g lá dứa tươi (bó lại), 200g đường phèn, 5.5 lít nước.</li><li>Rửa sạch atiso và lá dứa. Cho vào nồi cùng nước, đun sôi rồi hạ nhỏ lửa hầm 45-60 phút.</li><li>Vớt lá dứa ra, cho đường phèn vào khuấy tan rồi tắt bếp. Lọc bỏ bã atiso.</li></ol><p class="font-semibold mt-4">Phục vụ:</p><ul class="list-disc list-inside space-y-2"><li><b>Uống nóng:</b> Rót trà nóng ra ly.</li><li><b>Uống lạnh Size S:</b> Rót 250ml trà, thêm đá.</li><li><b>Uống lạnh Size M:</b> Rót 350ml trà, thêm đá.</li></ul>`},
        { id: 8, category: 'C', name: "Trà Atiso Đỏ Cam Vàng", keyIngredients: ['atiso đỏ', 'cam vàng'], image: "https://placehold.co/600x400/FEE2E2/DC2626?text=Tr%C3%A0+Atiso+%C4%90%E1%BB%8F+Cam", costTable: [{ ingredient: 'Trà Atiso đỏ (Hibiscus)', quantityS: '3g', costS: '540đ', quantityM: '4g', costM: '720đ' },{ ingredient: 'Cam sành vắt nước', quantityS: '80ml', costS: '2.500đ', quantityM: '110ml', costM: '3.750đ' },{ ingredient: 'Nước đường', quantityS: '20ml', costS: '300đ', quantityM: '25ml', costM: '375đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '5.140đ', totalCostM: '7.045đ', instructions: `<p class="font-semibold">Chuẩn bị cốt trà:</p><p>Ủ 50g trà atiso đỏ với 1.5 lít nước sôi 95°C trong 10 phút. Lọc bã, làm nguội.</p><div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4 mt-4"><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Atiso đỏ:</b> 100ml</li><li><b>Nước cam vắt:</b> 80ml</li><li><b>Nước đường:</b> 20ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Atiso đỏ:</b> 130ml</li><li><b>Nước cam vắt:</b> 110ml</li><li><b>Nước đường:</b> 25ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện (Dùng bình lắc):</p><ol class="list-decimal list-inside space-y-2"><li>Cho tất cả nguyên liệu (trừ đá) vào bình lắc.</li><li>Thêm đá đầy bình và lắc đều khoảng 10 giây.</li><li>Đổ ra ly, trang trí bằng một lát cam vàng mỏng.</li></ol>`},
        { id: 9, category: 'C', name: "Trà Atiso Mật Ong Chanh", keyIngredients: ['atiso', 'mật ong', 'chanh'], image: "https://placehold.co/600x400/A7F3D0/047857?text=Tr%C3%A0+Atiso+M%E1%BA%ADt+Ong+Chanh", costTable: [{ ingredient: 'Cốt trà Atiso (nấu)', quantityS: '200ml', costS: '~1.500đ', quantityM: '280ml', costM: '~2.200đ' },{ ingredient: 'Mật ong', quantityS: '15ml', costS: '2.250đ', quantityM: '20ml', costM: '3.000đ' },{ ingredient: 'Nước cốt chanh', quantityS: '10ml', costS: '800đ', quantityM: '15ml', costM: '1.000đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '6.350đ', totalCostM: '8.400đ', instructions: `<p class="font-semibold">Chuẩn bị trà:</p><p>Nấu cốt trà atiso theo công thức món "Trà Atiso Lá Dứa Đường Phèn" và để nguội.</p><div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4 mt-4"><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Atiso:</b> 200ml</li><li><b>Mật ong:</b> 15ml</li><li><b>Nước cốt chanh:</b> 10ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Định Lượng - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Atiso:</b> 280ml</li><li><b>Mật ong:</b> 20ml</li><li><b>Nước cốt chanh:</b> 15ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện:</p><ol class="list-decimal list-inside space-y-2"><li>Cho cốt trà atiso, nước cốt chanh, và mật ong vào ly.</li><li>Dùng muỗng khuấy đều cho hỗn hợp hòa tan.</li><li>Thêm đá viên vào đầy ly (nếu phục vụ lạnh).</li><li>Trang trí với một lát chanh mỏng. Món này có thể phục vụ cả nóng và lạnh.</li></ol>`},
        { id: 10, category: 'D', name: 'Trà "Giao Thoa"', keyIngredients: ['trà ô long', 'dâu tằm', 'chanh dây', 'atiso đỏ'], image: "https://placehold.co/600x400/F9A8D4/BE185D?text=Tr%C3%A0+Giao+Thoa", costTable: [{ ingredient: 'Trà Ô Long', quantityS: '3g', costS: '750đ', quantityM: '4g', costM: '1.000đ' },{ ingredient: 'Siro Dâu Tằm', quantityS: '15ml', costS: '1.200đ', quantityM: '20ml', costM: '1.600đ' },{ ingredient: 'Cốt chanh dây tươi', quantityS: '15ml', costS: '900đ', quantityM: '20ml', costM: '1.200đ' },{ ingredient: 'Siro Atiso đỏ', quantityS: '10ml', costS: '700đ', quantityM: '15ml', costM: '1.050đ' },{ ingredient: 'Nước đường', quantityS: '10ml', costS: '150đ', quantityM: '15ml', costM: '225đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '5.500đ', totalCostM: '7.275đ', instructions: `<p class="font-semibold">Chuẩn bị cốt trà:</p><p>Ủ 50g trà Ô Long với 1.5 lít nước sôi 90°C trong 12 phút. Lọc bã, làm nguội.</p><div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4 mt-4"><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Ô Long:</b> 100ml</li><li><b>Siro Dâu Tằm:</b> 15ml</li><li><b>Cốt chanh dây:</b> 15ml</li><li><b>Siro Atiso đỏ:</b> 10ml</li><li><b>Nước đường:</b> 10ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Ô Long:</b> 130ml</li><li><b>Siro Dâu Tằm:</b> 20ml</li><li><b>Cốt chanh dây:</b> 20ml</li><li><b>Siro Atiso đỏ:</b> 15ml</li><li><b>Nước đường:</b> 15ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện (Dùng bình lắc):</p><ol class="list-decimal list-inside space-y-2"><li>Cho tất cả nguyên liệu (trừ đá) vào bình lắc.</li><li>Thêm đá đầy bình và lắc mạnh trong 10-15 giây.</li><li>Đổ ra ly, trang trí với một vài quả dâu tằm hoặc lát chanh.</li></ol>`},
        { id: 11, category: 'D', name: 'Trà Lài Dâu Tằm Chanh Dây', keyIngredients: ['trà lài', 'dâu tằm', 'chanh dây'], image: "https://placehold.co/600x400/FDA4AF/E11D48?text=Tr%C3%A0+L%C3%A0i+D%C3%A2u+T%E1%BA%B1m+Chanh+D%C3%A2y", costTable: [{ ingredient: 'Trà xanh lài', quantityS: '3g', costS: '600đ', quantityM: '4g', costM: '800đ' },{ ingredient: 'Siro Dâu Tằm', quantityS: '20ml', costS: '1.600đ', quantityM: '25ml', costM: '2.000đ' },{ ingredient: 'Cốt chanh dây tươi', quantityS: '15ml', costS: '900đ', quantityM: '20ml', costM: '1.200đ' },{ ingredient: 'Nước đường', quantityS: '10ml', costS: '150đ', quantityM: '15ml', costM: '225đ' },{ ingredient: 'Đá viên', quantityS: '150g', costS: '300đ', quantityM: '200g', costM: '400đ' },{ ingredient: 'Ly, nắp, ống hút', quantityS: '1 bộ', costS: '1.500đ', quantityM: '1 bộ', costM: '1.800đ' }], totalCostS: '5.050đ', totalCostM: '6.425đ', instructions: `<p class="font-semibold">Chuẩn bị cốt trà:</p><p>Ủ 50g trà lài với 1.5 lít nước sôi 85°C trong 7-8 phút. Lọc bã, làm nguội nhanh.</p><div class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-4 mt-4"><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size S</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Lài:</b> 100ml</li><li><b>Siro Dâu Tằm:</b> 20ml</li><li><b>Cốt chanh dây:</b> 15ml</li><li><b>Nước đường:</b> 10ml</li></ul></div><div><h4 class="font-semibold text-lg text-gray-800">Pha Chế - Size M</h4><ul class="list-disc list-inside mt-2 text-gray-600"><li><b>Cốt trà Lài:</b> 130ml</li><li><b>Siro Dâu Tằm:</b> 25ml</li><li><b>Cốt chanh dây:</b> 20ml</li><li><b>Nước đường:</b> 15ml</li></ul></div></div><p class="font-semibold mt-4">Các bước thực hiện (Dùng bình lắc):</p><ol class="list-decimal list-inside space-y-2"><li>Cho tất cả nguyên liệu (trừ đá) vào bình lắc.</li><li>Thêm đá viên đầy bình và lắc mạnh trong 15 giây.</li><li>Đổ ra ly và thưởng thức.</li></ol>`},
    ];

    let currentDrinkData = null;

    document.addEventListener('DOMContentLoaded', () => {
        const sections = {
            'A': document.querySelector('#dau-tam .grid'),
            'B': document.querySelector('#chanh-day .grid'),
            'C': document.querySelector('#thao-moc .grid'),
            'D': document.querySelector('#ket-hop .grid'),
        };

        drinksData.forEach(drink => {
            const container = sections[drink.category];
            if (container) {
                const drinkCard = document.createElement('div');
                drinkCard.className = 'drink-card bg-white rounded-xl shadow-md overflow-hidden cursor-pointer';
                drinkCard.setAttribute('data-id', drink.id);
                drinkCard.innerHTML = `<img src="${drink.image}" alt="${drink.name}" class="w-full h-48 object-cover"><div class="p-5"><h3 class="font-bold text-lg text-gray-800">${drink.name}</h3><p class="text-sm text-gray-500 mt-1">Tổng cost từ: ${drink.totalCostS}</p></div>`;
                container.appendChild(drinkCard);
            }
        });
        
        // --- MODAL & EVENT LISTENERS ---
        const modal = document.getElementById('drinkModal');
        const modalContent = document.getElementById('modalContent');
        const closeModalBtn = document.getElementById('closeModal');
        const geminiModal = document.getElementById('geminiModal');
        const closeGeminiModalBtn = document.getElementById('closeGeminiModal');
        
        const openModal = (modalElement) => {
            modalElement.classList.remove('hidden');
            modalElement.classList.add('flex');
            setTimeout(() => {
                modalElement.style.opacity = '1';
                modalElement.querySelector('.modal-content').classList.remove('scale-95');
            }, 10);
        };

        const closeModalFunc = (modalElement) => {
            modalElement.style.opacity = '0';
            modalElement.querySelector('.modal-content').classList.add('scale-95');
            setTimeout(() => {
                modalElement.classList.add('hidden');
                modalElement.classList.remove('flex');
            }, 300);
        };
        
        closeModalBtn.addEventListener('click', () => closeModalFunc(modal));
        modal.addEventListener('click', (e) => e.target === modal && closeModalFunc(modal));
        closeGeminiModalBtn.addEventListener('click', () => closeModalFunc(geminiModal));
        geminiModal.addEventListener('click', (e) => e.target === geminiModal && closeModalFunc(geminiModal));

        document.querySelectorAll('.drink-card').forEach(item => {
            item.addEventListener('click', () => {
                const drinkId = item.getAttribute('data-id');
                const drink = drinksData.find(d => d.id == drinkId);
                currentDrinkData = drink;
                
                if (drink) {
                    document.getElementById('modalName').textContent = drink.name;
                    document.getElementById('modalImage').src = drink.image;
                    
                    const costTable = document.getElementById('modalCostTable');
                    costTable.innerHTML = '';
                    drink.costTable.forEach(item => {
                        costTable.innerHTML += `<tr class="hover:bg-gray-50"><td class="p-3 text-sm text-gray-700 border-b">${item.ingredient}</td><td class="p-3 text-sm text-gray-700 border-b text-center">${item.quantityS}</td><td class="p-3 text-sm text-gray-700 border-b text-center">${item.costS}</td><td class="p-3 text-sm text-gray-700 border-b text-center">${item.quantityM}</td><td class="p-3 text-sm text-gray-700 border-b text-center">${item.costM}</td></tr>`;
                    });

                    document.getElementById('modalTotalCostS').textContent = drink.totalCostS;
                    document.getElementById('modalTotalCostM').textContent = drink.totalCostM;
                    document.getElementById('modalInstructions').innerHTML = drink.instructions;
                    document.getElementById('drinkDescriptionText').textContent = 'Nhấp vào nút để AI tạo một mô tả lôi cuốn cho món nước này!';
                    document.getElementById('drinkDescriptionText').classList.remove('hidden');
                    document.getElementById('desc-loading-spinner').classList.add('hidden');
                    
                    openModal(modal);
                }
            });
        });

        // --- GEMINI API INTEGRATION ---
        const apiKey = ""; 
        const apiUrlFlash = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
        const generateRecipeBtn = document.getElementById('generateRecipeBtn');
        const generateDescBtn = document.getElementById('generateDescBtn');
        const ingredientInput = document.getElementById('ingredientInput');

        async function callGeminiAPI(payload, retries = 3, delay = 1000) {
            for (let i = 0; i < retries; i++) {
                try {
                    const response = await fetch(apiUrlFlash, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) {
                        throw new Error(`HTTP error! status: ${response.status}`);
                    }
                    return await response.json();
                } catch (error) {
                    if (i === retries - 1) throw error;
                    await new Promise(res => setTimeout(res, delay * Math.pow(2, i)));
                }
            }
        }

        const setLoadingState = (button, spinner, textElement, isLoading) => {
            if (isLoading) {
                button.disabled = true;
                button.classList.add('cursor-not-allowed');
                spinner.classList.remove('hidden');
                textElement.classList.add('hidden');
            } else {
                button.disabled = false;
                button.classList.remove('cursor-not-allowed');
                spinner.classList.add('hidden');
                textElement.classList.remove('hidden');
            }
        };

        // Feature 1: Generate New Recipe
        generateRecipeBtn.addEventListener('click', async () => {
            const ingredient = ingredientInput.value.trim();
            if (!ingredient) {
                alert('Vui lòng nhập một nguyên liệu!');
                return;
            }

            const spinner = document.getElementById('loading-spinner');
            const btnText = document.getElementById('generate-btn-text');
            setLoadingState(generateRecipeBtn, spinner, btnText, true);

            const geminiModalBody = document.getElementById('geminiModalBody');
            const recipeContent = document.getElementById('geminiRecipeContent');
            const errorContent = document.getElementById('geminiError');
            
            recipeContent.classList.add('hidden');
            errorContent.classList.add('hidden');

            const prompt = `Act as an expert Vietnamese mixologist. Based on the primary ingredient '${ingredient}', create a new, unique beverage recipe suitable for a cafe. Provide a creative Vietnamese name, a list of ingredients with quantities for a 500ml glass, and step-by-step instructions. The recipe must be simple to prepare.`;
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: { type: "OBJECT", properties: { "name": { "type": "STRING" }, "ingredients": { "type": "ARRAY", "items": { "type": "STRING" } }, "instructions": { "type": "ARRAY", "items": { "type": "STRING" } } }, required: ["name", "ingredients", "instructions"] }
                }
            };

            try {
                const result = await callGeminiAPI(payload);
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text;
                if (text) {
                    const recipe = JSON.parse(text);
                    document.getElementById('geminiRecipeName').textContent = recipe.name;
                    const ingredientsList = document.getElementById('geminiRecipeIngredients');
                    const instructionsList = document.getElementById('geminiRecipeInstructions');
                    ingredientsList.innerHTML = recipe.ingredients.map(ing => `<li>${ing}</li>`).join('');
                    instructionsList.innerHTML = recipe.instructions.map(step => `<li>${step}</li>`).join('');
                    recipeContent.classList.remove('hidden');
                } else {
                    throw new Error('Invalid response from API');
                }
            } catch (error) {
                errorContent.classList.remove('hidden');
            } finally {
                setLoadingState(generateRecipeBtn, spinner, btnText, false);
                openModal(geminiModal);
            }
        });

        // Feature 2: Generate Drink Description
        generateDescBtn.addEventListener('click', async () => {
            if (!currentDrinkData) return;
            
            const descText = document.getElementById('drinkDescriptionText');
            const descSpinner = document.getElementById('desc-loading-spinner');
            descText.classList.add('hidden');
            descSpinner.classList.remove('hidden');
            generateDescBtn.disabled = true;

            const prompt = `You are a food blogger writing in Vietnamese. Write a short, enticing, and sensory description (around 30-40 words) for a drink called '${currentDrinkData.name}'. Its main ingredients are: ${currentDrinkData.keyIngredients.join(', ')}. The description should make customers crave it. Respond with ONLY the description text as a single string.`;
            const payload = { contents: [{ parts: [{ text: prompt }] }] };

            try {
                const result = await callGeminiAPI(payload);
                const description = result.candidates?.[0]?.content?.parts?.[0]?.text;
                descText.textContent = description || "Không thể tạo mô tả lúc này. Vui lòng thử lại.";
            } catch (error) {
                descText.textContent = "Đã xảy ra lỗi khi kết nối với AI. Vui lòng thử lại sau.";
            } finally {
                descText.classList.remove('hidden');
                descSpinner.classList.add('hidden');
                generateDescBtn.disabled = false;
            }
        });
    });
</script>
</body>
</html>

