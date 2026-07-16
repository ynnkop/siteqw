<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sangmyung University - Seoul & Cheonan, South Korea</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0px);
            }
            50% {
                transform: translateY(-20px);
            }
        }

        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(-50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .fade-in-up {
            animation: fadeInUp 1s ease-out forwards;
        }

        .float {
            animation: float 3s ease-in-out infinite;
        }

        .slide-in-left {
            animation: slideInLeft 0.8s ease-out forwards;
        }

        .slide-in-right {
            animation: slideInRight 0.8s ease-out forwards;
        }

        .gradient-bg {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }

        .gradient-bg-2 {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
        }

        .gradient-bg-3 {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
        }

        .gradient-bg-4 {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
        }

        .card-hover {
            transition: all 0.3s ease;
        }

        .card-hover:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
        }

        .parallax {
            background-attachment: fixed;
            background-position: center;
            background-repeat: no-repeat;
            background-size: cover;
        }

        .timeline-item {
            opacity: 0;
            transform: translateX(-50px);
            transition: all 0.5s ease;
        }

        .timeline-item.visible {
            opacity: 1;
            transform: translateX(0);
        }

        .stat-number {
            font-size: 3rem;
            font-weight: bold;
            color: #667eea;
        }

        .custom-shape {
            clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%);
        }

        nav {
            backdrop-filter: blur(10px);
            background-color: rgba(255, 255, 255, 0.9);
        }

        .section-padding {
            padding: 80px 20px;
        }

        @media (max-width: 768px) {
            .stat-number {
                font-size: 2rem;
            }
            .section-padding {
                padding: 40px 20px;
            }
        }
    </style>
</head>
<body class="font-sans">
    <!-- Navigation -->
    <nav class="fixed w-full top-0 z-50 shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center">
                    <span class="text-2xl font-bold text-purple-700">상명대학교</span>
                    <span class="ml-2 text-xl font-semibold text-gray-700">Sangmyung University</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#about" class="text-gray-700 hover:text-purple-600 transition">About</a>
                    <a href="#history" class="text-gray-700 hover:text-purple-600 transition">History</a>
                    <a href="#campuses" class="text-gray-700 hover:text-purple-600 transition">Campuses</a>
                    <a href="#academics" class="text-gray-700 hover:text-purple-600 transition">Academics</a>
                    <a href="#achievements" class="text-gray-700 hover:text-purple-600 transition">Achievements</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="gradient-bg custom-shape min-h-screen flex items-center justify-center text-white relative overflow-hidden pt-16">
        <div class="absolute inset-0 opacity-10">
            <div class="absolute top-20 left-20 w-72 h-72 bg-white rounded-full float"></div>
            <div class="absolute bottom-20 right-20 w-96 h-96 bg-white rounded-full float" style="animation-delay: 1s;"></div>
        </div>
        <div class="text-center z-10 px-4">
            <h1 class="text-6xl md:text-8xl font-bold mb-6 fade-in-up">Sangmyung University</h1>
            <h2 class="text-3xl md:text-5xl mb-4 fade-in-up" style="animation-delay: 0.2s;">상명대학교</h2>
            <p class="text-xl md:text-2xl mb-8 fade-in-up" style="animation-delay: 0.4s;">Building Tomorrow's Leaders Since 1937</p>
            <p class="text-lg md:text-xl mb-12 fade-in-up" style="animation-delay: 0.6s;">Seoul & Cheonan, South Korea</p>
            <a href="#about" class="bg-white text-purple-700 px-8 py-4 rounded-full text-lg font-semibold hover:bg-gray-100 transition inline-block fade-in-up" style="animation-delay: 0.8s;">Discover More</a>
        </div>
    </section>

    <!-- Quick Stats -->
    <section class="section-padding bg-gray-50">
        <div class="max-w-7xl mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 text-center">
                <div class="card-hover bg-white p-8 rounded-xl shadow-lg">
                    <div class="stat-number counter" data-target="87">0</div>
                    <p class="text-xl text-gray-600 mt-2">Years of Excellence</p>
                </div>
                <div class="card-hover bg-white p-8 rounded-xl shadow-lg">
                    <div class="stat-number counter" data-target="15000">0</div>
                    <p class="text-xl text-gray-600 mt-2">Students</p>
                </div>
                <div class="card-hover bg-white p-8 rounded-xl shadow-lg">
                    <div class="stat-number counter" data-target="7">0</div>
                    <p class="text-xl text-gray-600 mt-2">Colleges</p>
                </div>
                <div class="card-hover bg-white p-8 rounded-xl shadow-lg">
                    <div class="stat-number counter" data-target="2">0</div>
                    <p class="text-xl text-gray-600 mt-2">Campuses</p>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="section-padding bg-white">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-5xl font-bold text-center mb-16 text-gray-800">About Sangmyung University</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
                <div class="slide-in-left">
                    <h3 class="text-3xl font-bold mb-6 text-purple-700">A Legacy of Innovation</h3>
                    <p class="text-lg text-gray-700 mb-4 leading-relaxed">
                        Sangmyung University (상명대학교) is a prestigious private university in South Korea, established in 1937 as Sangmyung Institute. With over 85 years of academic excellence, Sangmyung has grown into a comprehensive university known for its innovative educational programs and research achievements.
                    </p>
                    <p class="text-lg text-gray-700 mb-4 leading-relaxed">
                        The university's name "Sangmyung" (상명) derives from the Chinese characters meaning "to illuminate virtue," reflecting its mission to cultivate ethical leaders who contribute to society with knowledge and moral integrity.
                    </p>
                    <p class="text-lg text-gray-700 leading-relaxed">
                        Located in two strategic locations - Seoul and Cheonan - Sangmyung University offers students access to both metropolitan opportunities and a serene learning environment.
                    </p>
                </div>
                <div class="slide-in-right">
                    <div class="bg-gradient-to-br from-purple-400 to-indigo-600 p-8 rounded-2xl shadow-2xl text-white">
                        <h4 class="text-2xl font-bold mb-6">Core Values</h4>
                        <ul class="space-y-4">
                            <li class="flex items-start">
                                <span class="text-3xl mr-4">🎓</span>
                                <div>
                                    <h5 class="font-semibold text-xl">Academic Excellence</h5>
                                    <p>Pursuing world-class education and research</p>
                                </div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-3xl mr-4">💡</span>
                                <div>
                                    <h5 class="font-semibold text-xl">Innovation</h5>
                                    <p>Fostering creativity and technological advancement</p>
                                </div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-3xl mr-4">🌏</span>
                                <div>
                                    <h5 class="font-semibold text-xl">Global Leadership</h5>
                                    <p>Preparing students for international success</p>
                                </div>
                            </li>
                            <li class="flex items-start">
                                <span class="text-3xl mr-4">🤝</span>
                                <div>
                                    <h5 class="font-semibold text-xl">Social Responsibility</h5>
                                    <p>Contributing to community and societal development</p>
                                </div>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- History Timeline -->
    <section id="history" class="section-padding gradient-bg-3">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-5xl font-bold text-center mb-16 text-white">Our Journey</h2>
            <div class="relative">
                <div class="absolute left-1/2 transform -translate-x-1/2 h-full w-1 bg-white opacity-30"></div>
                <div class="space-y-12">
                    <div class="timeline-item flex items-center justify-end md:justify-start">
                        <div class="bg-white p-6 rounded-lg shadow-xl md:w-5/12 card-hover">
                            <span class="text-purple-700 font-bold text-xl">1937</span>
                            <h4 class="text-2xl font-bold mt-2 mb-2">Foundation</h4>
                            <p class="text-gray-700">Established as Sangmyung Institute, beginning a journey of educational excellence in Korea.</p>
                        </div>
                    </div>
                    <div class="timeline-item flex items-center justify-start md:justify-end">
                        <div class="bg-white p-6 rounded-lg shadow-xl md:w-5/12 card-hover">
                            <span class="text-purple-700 font-bold text-xl">1965</span>
                            <h4 class="text-2xl font-bold mt-2 mb-2">College Status</h4>
                            <p class="text-gray-700">Upgraded to Sangmyung College, expanding academic programs and student enrollment.</p>
                        </div>
                    </div>
                    <div class="timeline-item flex items-center justify-end md:justify-start">
                        <div class="bg-white p-6 rounded-lg shadow-xl md:w-5/12 card-hover">
                            <span class="text-purple-700 font-bold text-xl">1986</span>
                            <h4 class="text-2xl font-bold mt-2 mb-2">University Promotion</h4>
                            <p class="text-gray-700">Achieved university status as Sangmyung Women's University, marking a significant milestone.</p>
                        </div>
                    </div>
                    <div class="timeline-item flex items-center justify-start md:justify-end">
                        <div class="bg-white p-6 rounded-lg shadow-xl md:w-5/12 card-hover">
                            <span class="text-purple-700 font-bold text-xl">1996</span>
                            <h4 class="text-2xl font-bold mt-2 mb-2">Cheonan Campus</h4>
                            <p class="text-gray-700">Opened the Cheonan Campus, expanding educational opportunities and facilities.</p>
                        </div>
                    </div>
                    <div class="timeline-item flex items-center justify-end md:justify-start">
                        <div class="bg-white p-6 rounded-lg shadow-xl md:w-5/12 card-hover">
                            <span class="text-purple-700 font-bold text-xl">2001</span>
                            <h4 class="text-2xl font-bold mt-2 mb-2">Coeducational Transition</h4>
                            <p class="text-gray-700">Became a coeducational institution as Sangmyung University, welcoming male students.</p>
                        </div>
                    </div>
                    <div class="timeline-item flex items-center justify-start md:justify-end">
                        <div class="bg-white p-6 rounded-lg shadow-xl md:w-5/12 card-hover">
                            <span class="text-purple-700 font-bold text-xl">2024</span>
                            <h4 class="text-2xl font-bold mt-2 mb-2">Modern Excellence</h4>
                            <p class="text-gray-700">Continuing to lead in education, research, and innovation with cutting-edge programs and global partnerships.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Campuses Section -->
    <section id="campuses" class="section-padding bg-white">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-5xl font-bold text-center mb-16 text-gray-800">Our Campuses</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <!-- Seoul Campus -->
                <div class="card-hover bg-gradient-to-br from-purple-500 to-indigo-600 rounded-2xl shadow-2xl overflow-hidden">
                    <div class="p-8 text-white">
                        <h3 class="text-4xl font-bold mb-4">Seoul Campus</h3>
                        <p class="text-xl mb-6">서울캠퍼스</p>
                        <div class="space-y-4 mb-6">
                            <p class="flex items-start">
                                <span class="text-2xl mr-3">📍</span>
                                <span>20 Hongjimun 2-gil, Jongno-gu, Seoul</span>
                            </p>
                            <p class="flex items-start">
                                <span class="text-2xl mr-3">🏙️</span>
                                <span>Located in the heart of Seoul, offering easy access to cultural and business centers</span>
                            </p>
                        </div>
                        <h4 class="text-2xl font-bold mb-4">Key Features:</h4>
                        <ul class="space-y-2">
                            <li>✦ Liberal Arts & Humanities programs</li>
                            <li>✦ Social Sciences & Business Administration</li>
                            <li>✦ Design & Arts programs</li>
                            <li>✦ Information & Communication studies</li>
                            <li>✦ Modern library and research facilities</li>
                            <li>✦ Close to cultural landmarks and industry hubs</li>
                            <li>✦ Graduate schools and research centers</li>
                        </ul>
                    </div>
                </div>

                <!-- Cheonan Campus -->
                <div class="card-hover bg-gradient-to-br from-blue-500 to-cyan-600 rounded-2xl shadow-2xl overflow-hidden">
                    <div class="p-8 text-white">
                        <h3 class="text-4xl font-bold mb-4">Cheonan Campus</h3>
                        <p class="text-xl mb-6">천안캠퍼스</p>
                        <div class="space-y-4 mb-6">
                            <p class="flex items-start">
                                <span class="text-2xl mr-3">📍</span>
                                <span>31 Sangmyung-daero, Dongnam-gu, Cheonan, Chungcheongnam-do</span>
                            </p>
                            <p class="flex items-start">
                                <span class="text-2xl mr-3">🌳</span>
                                <span>Spacious campus with state-of-the-art facilities in a natural environment</span>
                            </p>
                        </div>
                        <h4 class="text-2xl font-bold mb-4">Key Features:</h4>
                        <ul class="space-y-2">
                            <li>✦ Science & Engineering programs</li>
                            <li>✦ Computer Science & Software</li>
                            <li>✦ Sports Science & Physical Education</li>
                            <li>✦ Music & Performing Arts</li>
                            <li>✦ Advanced laboratories and equipment</li>
                            <li>✦ Sports facilities and performance halls</li>
                            <li>✦ Spacious dormitories and student amenities</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Academics Section -->
    <section id="academics" class="section-padding gradient-bg-4">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-5xl font-bold text-center mb-16 text-white">Academic Excellence</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- College 1 -->
                <div class="card-hover bg-white rounded-xl shadow-xl p-8">
                    <div class="text-5xl mb-4">📚</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">College of Humanities</h3>
                    <ul class="text-gray-700 space-y-2">
                        <li>• Korean Language & Literature</li>
                        <li>• English Language & Literature</li>
                        <li>• Chinese Language & Literature</li>
                        <li>• Japanese Language & Literature</li>
                        <li>• History & Culture</li>
                        <li>• Philosophy & Ethics</li>
                    </ul>
                </div>

                <!-- College 2 -->
                <div class="card-hover bg-white rounded-xl shadow-xl p-8">
                    <div class="text-5xl mb-4">💼</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">College of Social Sciences</h3>
                    <ul class="text-gray-700 space-y-2">
                        <li>• Business Administration</li>
                        <li>• Economics & Finance</li>
                        <li>• Public Administration</li>
                        <li>• Political Science</li>
                        <li>• Psychology</li>
                        <li>• Social Welfare</li>
                    </ul>
                </div>

                <!-- College 3 -->
                <div class="card-hover bg-white rounded-xl shadow-xl p-8">
                    <div class="text-5xl mb-4">💻</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">College of Engineering</h3>
                    <ul class="text-gray-700 space-y-2">
                        <li>• Computer Science & Engineering</li>
                        <li>• Software Engineering</li>
                        <li>• Electrical Engineering</li>
                        <li>• Electronic Engineering</li>
                        <li>• Information Security</li>
                        <li>• Industrial Engineering</li>
                    </ul>
                </div>

                <!-- College 4 -->
                <div class="card-hover bg-white rounded-xl shadow-xl p-8">
                    <div class="text-5xl mb-4">🎨</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">College of Arts & Design</h3>
                    <ul class="text-gray-700 space-y-2">
                        <li>• Visual Design</li>
                        <li>• Industrial Design</li>
                        <li>• Fashion Design</li>
                        <li>• Animation & Game Design</li>
                        <li>• Fine Arts</li>
                        <li>• Crafts & Jewelry Design</li>
                    </ul>
                </div>

                <!-- College 5 -->
                <div class="card-hover bg-white rounded-xl shadow-xl p-8">
                    <div class="text-5xl mb-4">🎵</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">College of Arts</h3>
                    <ul class="text-gray-700 space-y-2">
                        <li>• Music Performance</li>
                        <li>• Music Composition</li>
                        <li>• Theater & Film</li>
                        <li>• Dance</li>
                        <li>• Musical Theater</li>
                        <li>• Broadcasting & Entertainment</li>
                    </ul>
                </div>

                <!-- College 6 -->
                <div class="card-hover bg-white rounded-xl shadow-xl p-8">
                    <div class="text-5xl mb-4">⚽</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">College of Sports Science</h3>
                    <ul class="text-gray-700 space-y-2">
                        <li>• Sports Science</li>
                        <li>• Physical Education</li>
                        <li>• Sports Management</li>
                        <li>• Taekwondo Studies</li>
                        <li>• Sports Medicine</li>
                        <li>• Exercise Rehabilitation</li>
                    </ul>
                </div>

                <!-- College 7 -->
                <div class="card-hover bg-white rounded-xl shadow-xl p-8 md:col-span-2 lg:col-span-1">
                    <div class="text-5xl mb-4">🔬</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">College of Natural Sciences</h3>
                    <ul class="text-gray-700 space-y-2">
                        <li>• Mathematics</li>
                        <li>• Statistics & Data Science</li>
                        <li>• Chemistry</li>
                        <li>• Life Sciences</li>
                        <li>• Environmental Science</li>
                        <li>• Food & Nutrition</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Achievements Section -->
    <section id="achievements" class="section-padding bg-white">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-5xl font-bold text-center mb-16 text-gray-800">Achievements & Recognition</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <div class="space-y-8">
                    <div class="card-hover bg-gradient-to-r from-purple-100 to-indigo-100 p-8 rounded-xl border-l-4 border-purple-600">
                        <h3 class="text-2xl font-bold mb-3 text-purple-700">🏆 Academic Excellence</h3>
                        <p class="text-gray-700">Consistently ranked among Korea's top private universities for educational quality and student satisfaction.</p>
                    </div>
                    <div class="card-hover bg-gradient-to-r from-blue-100 to-cyan-100 p-8 rounded-xl border-l-4 border-blue-600">
                        <h3 class="text-2xl font-bold mb-3 text-blue-700">🌍 Global Partnerships</h3>
                        <p class="text-gray-700">Over 200 international exchange agreements with universities across 40+ countries worldwide.</p>
                    </div>
                    <div class="card-hover bg-gradient-to-r from-green-100 to-emerald-100 p-8 rounded-xl border-l-4 border-green-600">
                        <h3 class="text-2xl font-bold mb-3 text-green-700">💡 Innovation Hub</h3>
                        <p class="text-gray-700">Leading research in IT, design, and creative industries with state-of-the-art facilities and technology centers.</p>
                    </div>
                </div>
                <div class="space-y-8">
                    <div class="card-hover bg-gradient-to-r from-pink-100 to-rose-100 p-8 rounded-xl border-l-4 border-pink-600">
                        <h3 class="text-2xl font-bold mb-3 text-pink-700">🎓 High Employment Rate</h3>
                        <p class="text-gray-700">Strong industry connections ensuring excellent career prospects for graduates in major corporations and organizations.</p>
                    </div>
                    <div class="card-hover bg-gradient-to-r from-yellow-100 to-orange-100 p-8 rounded-xl border-l-4 border-yellow-600">
                        <h3 class="text-2xl font-bold mb-3 text-yellow-700">🎨 Creative Excellence</h3>
                        <p class="text-gray-700">Renowned for outstanding programs in design, animation, and performing arts, producing award-winning talent.</p>
                    </div>
                    <div class="card-hover bg-gradient-to-r from-indigo-100 to-purple-100 p-8 rounded-xl border-l-4 border-indigo-600">
                        <h3 class="text-2xl font-bold mb-3 text-indigo-700">🏅 Sports Excellence</h3>
                        <p class="text-gray-700">Producing Olympic medalists and national athletes, particularly in Taekwondo and other sports disciplines.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Student Life Section -->
    <section class="section-padding gradient-bg-2">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-5xl font-bold text-center mb-16 text-white">Student Life</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="card-hover bg-white rounded-xl shadow-xl p-8 text-center">
                    <div class="text-6xl mb-4">🎭</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">Clubs & Activities</h3>
                    <p class="text-gray-700">Over 100 student clubs covering arts, sports, academics, and cultural activities.</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-xl p-8 text-center">
                    <div class="text-6xl mb-4">🏢</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">Modern Facilities</h3>
                    <p class="text-gray-700">State-of-the-art libraries, labs, studios, sports centers, and comfortable dormitories.</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-xl p-8 text-center">
                    <div class="text-6xl mb-4">🌏</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">Exchange Programs</h3>
                    <p class="text-gray-700">Semester abroad opportunities and international summer programs in partner universities.</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-xl p-8 text-center">
                    <div class="text-6xl mb-4">💰</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">Scholarships</h3>
                    <p class="text-gray-700">Merit-based and need-based scholarships supporting students' academic pursuits.</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-xl p-8 text-center">
                    <div class="text-6xl mb-4">🤝</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">Career Support</h3>
                    <p class="text-gray-700">Comprehensive career counseling, internship programs, and job placement services.</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-xl p-8 text-center">
                    <div class="text-6xl mb-4">🍜</div>
                    <h3 class="text-2xl font-bold mb-4 text-purple-700">Campus Life</h3>
                    <p class="text-gray-700">Diverse dining options, convenience stores, cafes, and recreational facilities on campus.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Notable Alumni Section -->
    <section class="section-padding bg-gray-50">
        <div class="max-w-7xl mx-auto">
            <h2 class="text-5xl font-bold text-center mb-16 text-gray-800">Notable Alumni</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="card-hover bg-white rounded-xl shadow-lg p-6 text-center">
                    <div class="w-24 h-24 bg-purple-200 rounded-full mx-auto mb-4 flex items-center justify-center text-4xl">🎬</div>
                    <h4 class="font-bold text-xl mb-2">Entertainment</h4>
                    <p class="text-gray-600">Numerous actors, singers, and K-pop idols in the entertainment industry</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-lg p-6 text-center">
                    <div class="w-24 h-24 bg-blue-200 rounded-full mx-auto mb-4 flex items-center justify-center text-4xl">💼</div>
                    <h4 class="font-bold text-xl mb-2">Business Leaders</h4>
                    <p class="text-gray-600">CEOs and executives in major corporations and startups</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-lg p-6 text-center">
                    <div class="w-24 h-24 bg-green-200 rounded-full mx-auto mb-4 flex items-center justify-center text-4xl">🎨</div>
                    <h4 class="font-bold text-xl mb-2">Artists & Designers</h4>
                    <p class="text-gray-600">Award-winning designers in fashion, visual arts, and digital media</p>
                </div>
                <div class="card-hover bg-white rounded-xl shadow-lg p-6 text-center">
                    <div class="w-24 h-24 bg-yellow-200 rounded-full mx-auto mb-4 flex items-center justify-center text-4xl">🏅</div>
                    <h4 class="font-bold text-xl mb-2">Athletes</h4>
                    <p class="text-gray-600">Olympic medalists and professional athletes in various sports</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="section-padding gradient-bg">
        <div class="max-w-7xl mx-auto text-center text-white">
            <h2 class="text-5xl font-bold mb-8">Connect With Us</h2>
            <p class="text-xl mb-12">Join the Sangmyung University community and start your journey to excellence</p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <div class="bg-white bg-opacity-20 backdrop-blur-lg rounded-xl p-8">
                    <h3 class="text-2xl font-bold mb-4">Seoul Campus</h3>
                    <p class="mb-2">📍 20 Hongjimun 2-gil, Jongno-gu</p>
                    <p class="mb-2">Seoul 03016, South Korea</p>
                    <p>☎️ +82-2-2287-5114</p>
                </div>
                <div class="bg-white bg-opacity-20 backdrop-blur-lg rounded-xl p-8">
                    <h3 class="text-2xl font-bold mb-4">Cheonan Campus</h3>
                    <p class="mb-2">📍 31 Sangmyung-daero, Dongnam-gu</p>
                    <p class="mb-2">Cheonan 31066, South Korea</p>
                    <p>☎️ +82-41-550-5114</p>
                </div>
            </div>
            <div class="mt-12">
                <p class="text-2xl font-semibold">🌐 www.smu.ac.kr</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <h3 class="text-3xl font-bold mb-4">상명대학교 Sangmyung University</h3>
            <p class="text-gray-400 mb-4">Building Tomorrow's Leaders Since 1937</p>
            <p class="text-sm text-gray-500">© 2024 Sangmyung University. Educational Presentation.</p>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Counter animation for stats
        function animateCounter(element) {
            const target = parseInt(element.getAttribute('data-target'));
            const duration = 2000;
            const increment = target / (duration / 16);
            let current = 0;

            const timer = setInterval(() => {
                current += increment;
                if (current >= target) {
                    element.textContent = target.toLocaleString();
                    clearInterval(timer);
                } else {
                    element.textContent = Math.floor(current).toLocaleString();
                }
            }, 16);
        }

        // Intersection Observer for timeline and counters
        const observerOptions = {
            threshold: 0.2,
            rootMargin: '0px 0px -100px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    if (entry.target.classList.contains('timeline-item')) {
                        entry.target.classList.add('visible');
                    }
                    if (entry.target.classList.contains('counter')) {
                        animateCounter(entry.target);
                        observer.unobserve(entry.target);
                    }
                }
            });
        }, observerOptions);

        // Observe timeline items
        document.querySelectorAll('.timeline-item').forEach(item => {
            observer.observe(item);
        });

        // Observe counter elements
        document.querySelectorAll('.counter').forEach(counter => {
            observer.observe(counter);
        });

        // Navbar background change on scroll
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 100) {
                nav.style.backgroundColor = 'rgba(255, 255, 255, 0.95)';
                nav.style.boxShadow = '0 4px 6px rgba(0,0,0,0.1)';
            } else {
                nav.style.backgroundColor = 'rgba(255, 255, 255, 0.9)';
            }
        });

        // Add entrance animations to sections on scroll
        const sectionObserver = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('section').forEach(section => {
            section.style.opacity = '0';
            section.style.transform = 'translateY(30px)';
            section.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            sectionObserver.observe(section);
        });
    </script>
</body>
</html>
