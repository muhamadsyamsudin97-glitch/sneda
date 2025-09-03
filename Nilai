<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal Nilai Siswa - SMPN 2 Gondang</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        .bg-modern {
            background: 
                radial-gradient(circle at 20% 50%, rgba(16, 185, 129, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(5, 150, 105, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 40% 80%, rgba(4, 120, 87, 0.3) 0%, transparent 50%),
                linear-gradient(135deg, #10b981 0%, #059669 25%, #047857 50%, #065f46 75%, #064e3b 100%);
            background-size: 400px 400px, 300px 300px, 500px 500px, 100% 100%;
            background-attachment: fixed;
        }
        .card-shadow {
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .input-focus:focus {
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }
        .btn-hover:hover {
            transform: translateY(-1px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }
        .contact-info {
            background: linear-gradient(135deg, #f0fdfa 0%, #ccfbf1 100%);
        }
        .semester-tab.active {
            background-color: #2563eb;
            color: white;
            border-radius: 0.5rem;
        }
    </style>
</head>
<body class="bg-modern min-h-screen flex items-center justify-center p-4">
    <div class="w-full max-w-md">
        <!-- Kartu Login -->
        <div class="bg-white rounded-2xl card-shadow p-8 mb-6">
            <!-- Logo Sekolah -->
            <div class="text-center mb-8">
                <img src="https://iili.io/Fwt3O3G.png" 
                     alt="Logo SMPN 2 Gondang" 
                     class="mx-auto w-24 h-24 object-contain mb-6"
                     onerror="this.src=''; this.alt='Logo tidak dapat dimuat'; this.style.display='none';">
            </div>
            <!-- Header -->
            <div class="text-center mb-8">
                <h1 class="text-2xl font-bold text-gray-800 mb-3 tracking-wide">NILAI SISWA</h1>
                <h2 class="text-xl font-bold text-blue-600 mb-4" style="font-family: 'Inter', 'Segoe UI', sans-serif; letter-spacing: 0.5px;">SMPN 2 GONDANG</h2>
                <p class="text-sm text-gray-600 mb-4">Jl. Raya Dukuh, Desa Dukuh, Kecamatan Gondang, Tulungagung</p>
                <p class="text-xs text-gray-500 bg-gray-50 p-3 rounded-lg">
                    Nilai siswa semester 1 sampai dengan semester 6 kini dapat diakses secara online
                </p>
            </div>

            <!-- Form Login -->
            <form class="space-y-6">
                <!-- Input NIS -->
                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-2">
                        <i class="fas fa-id-card text-blue-600 mr-2"></i>
                        Nomor Induk Siswa (NIS)
                    </label>
                    <input type="text" 
                           placeholder="Masukkan NIS Anda"
                           class="w-full px-4 py-3 border border-gray-300 rounded-lg input-focus transition-all duration-200 outline-none">
                </div>

                <!-- Input Tanggal Lahir -->
                <div>
                    <label class="block text-sm font-bold text-gray-800 mb-2">
                        Tanggal Lahir
                    </label>
                    <div class="relative">
                        <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                            <i class="fas fa-calendar-alt text-blue-600 text-lg"></i>
                        </div>
                        <input type="text" 
                               placeholder="DD-MM-YYYY (contoh: 15-08-2005)"
                               pattern="\d{2}-\d{2}-\d{4}"
                               class="w-full pl-12 pr-4 py-3 border border-gray-300 rounded-lg input-focus transition-all duration-200 outline-none">
                    </div>
                </div>

                <!-- Tombol Login -->
                <button type="button" 
                        onclick="handleLogin()"
                        class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 px-6 rounded-lg btn-hover transition-all duration-200 flex items-center justify-center space-x-2">
                    <i class="fas fa-lock"></i>
                    <span>Masuk</span>
                </button>

                <!-- Link Hubungi Operator -->
                <div class="text-center">
                    <button type="button" 
                            onclick="toggleContactInfo()"
                            class="text-purple-600 hover:text-purple-700 text-sm font-medium transition-colors duration-200">
                        Hubungi Operator
                    </button>
                </div>
            </form>
        </div>

        <!-- Modal Overlay -->
        <div id="modalOverlay" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 hidden z-50">
            <!-- Kotak Informasi Kontak -->
            <div id="contactInfo" class="bg-white rounded-xl p-6 max-w-md w-full relative">
                <button onclick="toggleContactInfo()" class="absolute top-4 right-4 text-gray-500 hover:text-gray-700">
                    <i class="fas fa-times text-xl"></i>
                </button>
                <h3 class="font-semibold text-gray-800 mb-4 text-center">Informasi Kontak</h3>
                <div class="space-y-3">
                    <div class="flex items-start space-x-3">
                        <i class="fas fa-phone text-purple-600 mt-1"></i>
                        <div>
                            <p class="font-medium text-gray-800">P. Syamsudin</p>
                            <p class="text-gray-600">085649957016</p>
                        </div>
                    </div>
                    <div class="flex items-start space-x-3">
                        <i class="fas fa-envelope text-purple-600 mt-1"></i>
                        <div>
                            <p class="text-gray-600">muhamadsyamsudin97@gmail.com</p>
                        </div>
                    </div>
                    <div class="flex items-start space-x-3">
                        <i class="fas fa-desktop text-purple-600 mt-1"></i>
                        <div>
                            <p class="text-gray-600">Atau berkunjung langsung ke Lab. Komputer SMPN 2 Gondang</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <div class="text-center text-white text-sm">
            <p class="mb-2">© 2026 SMP Negeri 2 Gondang</p>
            <a href="#" class="text-white hover:text-purple-100 transition-colors duration-200">
                Sistem Informasi Nilai Siswa
            </a>
        </div>
    </div>

    <!-- Dashboard Siswa (Hidden by default) -->
    <div id="studentDashboard" class="w-full max-w-6xl mx-auto hidden">
        <div class="bg-white rounded-2xl card-shadow p-8">
            <!-- Header Dashboard -->
            <div class="flex justify-between items-center mb-6">
                <div class="flex items-center space-x-4">
                    <img src="https://iili.io/Fwt3O3G.png" 
                         alt="Logo SMPN 2 Gondang" 
                         class="w-16 h-16 object-contain"
                         onerror="this.src=''; this.alt='Logo tidak dapat dimuat'; this.style.display='none';">
                    <div>
                        <h1 class="text-2xl font-bold text-gray-800">Dashboard Nilai Siswa</h1>
                        <p class="text-gray-600">SMPN 2 Gondang</p>
                    </div>
                </div>
                <button onclick="logout()" class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-lg transition-colors duration-200">
                    <i class="fas fa-sign-out-alt mr-2"></i>Keluar
                </button>
            </div>

            <!-- Informasi Siswa -->
            <div class="bg-gradient-to-r from-purple-50 to-indigo-50 rounded-xl p-6 mb-6">
                <h2 class="text-lg font-semibold text-gray-800 mb-4">Informasi Siswa</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-sm font-medium text-gray-600">Nama Lengkap</label>
                        <p id="studentName" class="text-lg font-semibold text-gray-800">-</p>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-600">Nomor Induk Siswa</label>
                        <p id="studentNIS" class="text-lg font-semibold text-gray-800">-</p>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-600">Tanggal Lahir</label>
                        <p id="studentBirthDate" class="text-lg font-semibold text-gray-800">-</p>
                    </div>
                    <div>
                        <label class="block text-sm font-medium text-gray-600">Rombongan Belajar</label>
                        <p id="studentRombel" class="text-lg font-semibold text-gray-800">-</p>
                    </div>
                </div>
                
                <!-- Link SMPB Jatim -->
                <div class="mt-4 text-center">
                    <a href="https://ilaaakkjsjsjsnsijsjs.my.canva.site/nilaispmbjatim2026" 
                       target="_blank"
                       class="inline-flex items-center px-6 py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-semibold rounded-lg transition-colors duration-200">
                        <i class="fas fa-external-link-alt mr-2"></i>
                        Nilai Untuk SMPB Jatim
                    </a>
                </div>
            </div>

            <!-- Nilai Akademik -->
            <div class="bg-white border border-gray-200 rounded-xl p-6">
                <h2 class="text-lg font-semibold text-gray-800 mb-4">Nilai Akademik</h2>
                
                <!-- Semester Tabs -->
                <div class="flex flex-wrap gap-2 mb-6 border-b">
                    <button onclick="showSemester(1)" id="tab-1" class="semester-tab px-4 py-2 text-sm font-medium rounded-t-lg border-b-2 border-transparent hover:border-purple-500 transition-colors duration-200">Semester 1</button>
                    <button onclick="showSemester(2)" id="tab-2" class="semester-tab px-4 py-2 text-sm font-medium rounded-t-lg border-b-2 border-transparent hover:border-purple-500 transition-colors duration-200">Semester 2</button>
                    <button onclick="showSemester(3)" id="tab-3" class="semester-tab px-4 py-2 text-sm font-medium rounded-t-lg border-b-2 border-transparent hover:border-purple-500 transition-colors duration-200">Semester 3</button>
                    <button onclick="showSemester(4)" id="tab-4" class="semester-tab px-4 py-2 text-sm font-medium rounded-t-lg border-b-2 border-transparent hover:border-purple-500 transition-colors duration-200">Semester 4</button>
                    <button onclick="showSemester(5)" id="tab-5" class="semester-tab px-4 py-2 text-sm font-medium rounded-t-lg border-b-2 border-transparent hover:border-purple-500 transition-colors duration-200">Semester 5</button>
                    <button onclick="showSemester(6)" id="tab-6" class="semester-tab px-4 py-2 text-sm font-medium rounded-t-lg border-b-2 border-transparent hover:border-purple-500 transition-colors duration-200">Semester 6</button>
                </div>

                <!-- Loading State -->
                <div id="gradesLoading" class="text-center py-8 text-gray-500">
                    <i class="fas fa-spinner fa-spin text-4xl mb-4"></i>
                    <p>Memuat data nilai...</p>
                </div>

                <!-- Grades Content -->
                <div id="gradesContent" class="hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-sm">
                            <thead>
                                <tr class="bg-gray-50">
                                    <th class="text-left p-4 font-bold text-gray-800 text-lg">Mata Pelajaran</th>
                                    <th class="text-center p-4 font-bold text-gray-800 text-lg">Nilai</th>
                                </tr>
                            </thead>
                            <tbody id="gradesTableBody">
                                <!-- Grades will be populated here -->
                            </tbody>
                        </table>
                    </div>
                    
                    <!-- Summary -->
                    <div class="mt-6 bg-gradient-to-r from-purple-50 to-indigo-50 rounded-lg p-4">
                        <div class="flex justify-between items-center">
                            <span class="font-semibold text-gray-700">Rata-rata Nilai:</span>
                            <span id="averageGrade" class="text-xl font-bold text-purple-600">-</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        let studentsData = [];
        let gradesData = {};
        let currentStudent = null;
        let currentSemester = 1;

        // URLs untuk setiap semester
        const semesterUrls = {
            1: 'https://docs.google.com/spreadsheets/d/e/2PACX-1vTeyjPmpD8QbJfOvsR7XbNVK_w_wwGHLnGis3AhtMKLPIVhkbV7SHWyU9VZtmO45c0z9HU2-icrqdZH/pub?output=csv',
            2: 'https://docs.google.com/spreadsheets/d/e/2PACX-1vTtDJodMhug26lkTj7alVZHmoJ_MTSV5SB4ev4OpdxHW8FrjeSqupHrSEcjUd-2yVVjnLPAjxPnqxrY/pub?output=csv',
            3: 'https://docs.google.com/spreadsheets/d/e/2PACX-1vQqIq4an18do88SQAy2Azs9CbPXlH6Nm5B_fI15vqAItrRhB65DTd-fC2PEyKOMfDtNGjen2KnwFAbw/pub?output=csv',
            4: 'https://docs.google.com/spreadsheets/d/e/2PACX-1vRIX6Ea4IU5Q4t912TkZFz0PLEY8lj5-WRxXLucvv8IcR8B72qILODovzUfCvwykJtzObTKOaF2S_FW/pub?output=csv',
            5: 'https://docs.google.com/spreadsheets/d/e/2PACX-1vQaE51ViRzbPwdGPnakA-eEL5e-SstZTcSWzGbc1AKn56SlZM8BWAl-f-pAgslNr-rHhLmusLslJvwO/pub?output=csv',
            6: 'https://docs.google.com/spreadsheets/d/e/2PACX-1vSUCtDICqukzmAjT0SrIikx2OcE2JRTH4vJ9KZ3pYG6htXq6vOfnQlszQETitr0X5-kNzMEM8nMoTdB/pub?output=csv'
        };

        // Nama mata pelajaran
        const subjects = [
            'Pendidikan Agama Islam dan Budi Pekerti',
            'Pendidikan Pancasila',
            'Bahasa Indonesia',
            'Matematika',
            'Ilmu Pengetahuan Alam',
            'Ilmu Pengetahuan Sosial',
            'Bahasa Inggris',
            'Seni Rupa',
            'Pendidikan Jasmani dan Olah Raga',
            'Informatika',
            'Bahasa Jawa'
        ];
        
        // Fetch data dari Google Sheets
        async function fetchStudentsData() {
            try {
                const response = await fetch(semesterUrls[1]);
                const csvText = await response.text();
                
                // Parse CSV data
                const rows = csvText.split('\n');
                studentsData = [];
                
                for (let i = 1; i < rows.length; i++) { // Skip header row
                    const columns = rows[i].split(',');
                    if (columns.length > 14) { // Ensure we have enough columns
                        studentsData.push({
                            name: columns[0]?.replace(/"/g, '').trim(),
                            nis: columns[1]?.replace(/"/g, '').trim(),
                            birthDate: columns[2]?.replace(/"/g, '').trim(),
                            rombel: columns[14]?.replace(/"/g, '').trim() // Column O (index 14)
                        });
                    }
                }
                console.log('Data siswa berhasil dimuat:', studentsData.length, 'siswa');
            } catch (error) {
                console.error('Error fetching data:', error);
                alert('Gagal memuat data siswa. Silakan coba lagi nanti.');
            }
        }

        // Fetch grades data untuk semester tertentu
        async function fetchGradesData(semester) {
            try {
                if (gradesData[semester]) {
                    return gradesData[semester];
                }

                const response = await fetch(semesterUrls[semester]);
                const csvText = await response.text();
                
                // Parse CSV data
                const rows = csvText.split('\n');
                const semesterGrades = [];
                
                for (let i = 1; i < rows.length; i++) { // Skip header row
                    const columns = rows[i].split(',');
                    if (columns.length > 13) { // Ensure we have enough columns
                        semesterGrades.push({
                            name: columns[0]?.replace(/"/g, '').trim(),
                            nis: columns[1]?.replace(/"/g, '').trim(),
                            birthDate: columns[2]?.replace(/"/g, '').trim(),
                            grades: {
                                pai: columns[3]?.replace(/"/g, '').trim(), // D
                                pancasila: columns[4]?.replace(/"/g, '').trim(), // E
                                indonesia: columns[5]?.replace(/"/g, '').trim(), // F
                                matematika: columns[6]?.replace(/"/g, '').trim(), // G
                                ipa: columns[7]?.replace(/"/g, '').trim(), // H
                                ips: columns[8]?.replace(/"/g, '').trim(), // I
                                english: columns[9]?.replace(/"/g, '').trim(), // J
                                seni: columns[10]?.replace(/"/g, '').trim(), // K
                                pjok: columns[11]?.replace(/"/g, '').trim(), // L
                                informatika: columns[12]?.replace(/"/g, '').trim(), // M
                                jawa: columns[13]?.replace(/"/g, '').trim() // N
                            }
                        });
                    }
                }
                
                gradesData[semester] = semesterGrades;
                return semesterGrades;
            } catch (error) {
                console.error('Error fetching grades data:', error);
                return [];
            }
        }

        function getGradePredicate(score) {
            const numScore = parseFloat(score);
            if (isNaN(numScore) || score === '' || score === '-') return '-';
            
            if (numScore >= 90) return 'A';
            if (numScore >= 80) return 'B';
            if (numScore >= 70) return 'C';
            if (numScore >= 60) return 'D';
            return 'E';
        }

        function getGradeColor(score) {
            const numScore = parseFloat(score);
            if (isNaN(numScore) || score === '' || score === '-') return 'text-gray-500';
            
            return 'text-blue-600 font-semibold';
        }

        async function showSemester(semester) {
            currentSemester = semester;
            
            // Update tab appearance
            document.querySelectorAll('.semester-tab').forEach(tab => {
                tab.classList.remove('active');
            });
            document.getElementById(`tab-${semester}`).classList.add('active');

            // Show loading
            document.getElementById('gradesLoading').classList.remove('hidden');
            document.getElementById('gradesContent').classList.add('hidden');

            try {
                // Fetch grades data for this semester
                const semesterGrades = await fetchGradesData(semester);
                
                // Find current student's grades
                const studentGrades = semesterGrades.find(s => 
                    s.nis === currentStudent.nis && s.birthDate === currentStudent.birthDate
                );

                if (studentGrades) {
                    displayGrades(studentGrades.grades);
                } else {
                    displayNoGrades();
                }
            } catch (error) {
                console.error('Error loading semester data:', error);
                displayNoGrades();
            }

            // Hide loading
            document.getElementById('gradesLoading').classList.add('hidden');
            document.getElementById('gradesContent').classList.remove('hidden');
        }

        function displayGrades(grades) {
            const tbody = document.getElementById('gradesTableBody');
            const gradeValues = Object.values(grades);
            
            tbody.innerHTML = '';
            let totalScore = 0;
            let validGrades = 0;

            subjects.forEach((subject, index) => {
                const gradeKeys = ['pai', 'pancasila', 'indonesia', 'matematika', 'ipa', 'ips', 'english', 'seni', 'pjok', 'informatika', 'jawa'];
                const grade = grades[gradeKeys[index]] || '-';
                const colorClass = getGradeColor(grade);

                const row = document.createElement('tr');
                const isEven = index % 2 === 0;
                row.className = `border-b hover:bg-gray-100 ${isEven ? 'bg-gray-50' : 'bg-white'}`;
                row.innerHTML = `
                    <td class="p-4 text-gray-800">${subject}</td>
                    <td class="p-4 text-center ${colorClass}">${grade}</td>
                `;
                tbody.appendChild(row);

                // Calculate average
                const numGrade = parseFloat(grade);
                if (!isNaN(numGrade)) {
                    totalScore += numGrade;
                    validGrades++;
                }
            });

            // Display average
            const average = validGrades > 0 ? (totalScore / validGrades).toFixed(2) : '-';
            document.getElementById('averageGrade').textContent = average;
            document.getElementById('averageGrade').className = `text-xl font-bold ${getGradeColor(average)}`;
        }

        function displayNoGrades() {
            const tbody = document.getElementById('gradesTableBody');
            tbody.innerHTML = `
                <tr>
                    <td colspan="2" class="p-8 text-center text-gray-500">
                        <i class="fas fa-exclamation-circle text-2xl mb-2"></i>
                        <p>Data nilai untuk semester ini belum tersedia</p>
                    </td>
                </tr>
            `;
            document.getElementById('averageGrade').textContent = '-';
        }

        function toggleContactInfo() {
            const modalOverlay = document.getElementById('modalOverlay');
            if (modalOverlay.classList.contains('hidden')) {
                modalOverlay.classList.remove('hidden');
                modalOverlay.style.animation = 'fadeIn 0.3s ease-in-out';
            } else {
                modalOverlay.classList.add('hidden');
            }
        }

        async function handleLogin() {
            const nisInput = document.querySelector('input[type="text"]');
            const dateInput = document.querySelector('input[placeholder="DD-MM-YYYY (contoh: 15-08-2005)"]');
            
            if (!nisInput.value.trim()) {
                alert('Silakan masukkan Nomor Induk Siswa (NIS)');
                nisInput.focus();
                return;
            }
            
            if (!dateInput.value) {
                alert('Silakan masukkan tanggal lahir Anda (format: DD-MM-YYYY)');
                dateInput.focus();
                return;
            }
            
            // Validasi format tanggal DD-MM-YYYY
            const datePattern = /^\d{2}-\d{2}-\d{4}$/;
            if (!datePattern.test(dateInput.value)) {
                alert('Format tanggal tidak valid. Gunakan format DD-MM-YYYY');
                dateInput.focus();
                return;
            }
            
            // Proses login
            const button = event.target;
            const originalText = button.innerHTML;
            button.innerHTML = '<i class="fas fa-spinner fa-spin mr-2"></i>Memproses...';
            button.disabled = true;
            
            try {
                // Jika data belum dimuat, muat terlebih dahulu
                if (studentsData.length === 0) {
                    await fetchStudentsData();
                }
                
                // Cari siswa berdasarkan NIS dan tanggal lahir
                const student = studentsData.find(s => 
                    s.nis === nisInput.value.trim() && 
                    s.birthDate === dateInput.value.trim()
                );
                
                if (student) {
                    // Login berhasil
                    currentStudent = student;
                    showDashboard(student);
                } else {
                    // Tampilkan pesan error dengan styling merah
                    const errorDiv = document.createElement('div');
                    errorDiv.className = 'text-red-600 text-center mb-4 font-medium';
                    errorDiv.innerHTML = '<i class="fas fa-exclamation-triangle mr-2"></i>NIS atau Tanggal Lahir salah, silahkan hubungi operator';
                    
                    // Hapus pesan error sebelumnya jika ada
                    const existingError = document.querySelector('.text-red-600.text-center');
                    if (existingError) {
                        existingError.remove();
                    }
                    
                    // Tambahkan pesan error sebelum tombol login
                    const loginButton = document.querySelector('button[onclick="handleLogin()"]');
                    loginButton.parentNode.insertBefore(errorDiv, loginButton);
                    
                    // Hapus pesan error setelah 5 detik
                    setTimeout(() => {
                        if (errorDiv.parentNode) {
                            errorDiv.remove();
                        }
                    }, 5000);
                }
            } catch (error) {
                console.error('Login error:', error);
                alert('Terjadi kesalahan saat login. Silakan coba lagi.');
            }
            
            button.innerHTML = originalText;
            button.disabled = false;
        }

        function showDashboard(student) {
            // Sembunyikan form login
            document.querySelector('.w-full.max-w-md').style.display = 'none';
            
            // Tampilkan dashboard
            const dashboard = document.getElementById('studentDashboard');
            dashboard.classList.remove('hidden');
            
            // Isi data siswa
            document.getElementById('studentName').textContent = student.name || '-';
            document.getElementById('studentNIS').textContent = student.nis || '-';
            document.getElementById('studentBirthDate').textContent = student.birthDate || '-';
            document.getElementById('studentRombel').textContent = student.rombel || '-';

            // Load semester 1 by default
            showSemester(1);
        }

        function logout() {
            // Tampilkan form login
            document.querySelector('.w-full.max-w-md').style.display = 'block';
            
            // Sembunyikan dashboard
            const dashboard = document.getElementById('studentDashboard');
            dashboard.classList.add('hidden');
            
            // Reset form
            document.querySelector('input[type="text"]').value = '';
            document.querySelector('input[placeholder="DD-MM-YYYY (contoh: 15-08-2005)"]').value = '';
            
            // Reset current student
            currentStudent = null;
        }

        // Load data saat halaman dimuat
        window.addEventListener('load', fetchStudentsData);

        // Animasi CSS untuk fade in
        const style = document.createElement('style');
        style.textContent = `
            @keyframes fadeIn {
                from { opacity: 0; transform: translateY(-10px); }
                to { opacity: 1; transform: translateY(0); }
            }
        `;
        document.head.appendChild(style);
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'979283fa91c634c9',t:'MTc1Njg3Mzg2NS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
