# webpagecreator-sudo.github.io
Geo's professional portfolio website
[index.html](https://github.com/user-attachments/files/23162831/index.html)<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Geonita Du Toit | Creative Business Architect</title>
    
    <!-- Social Media Meta Tags for Better Link Sharing -->
    <meta property="og:title" content="Geonita Du Toit | Creative Business Architect">
    <meta property="og:description" content="Bridging creative vision with operational excellence to build impactful solutions">
    <meta property="og:image" content="https://your-site.com/your-image.jpg">
    <meta property="og:url" content="https://your-site.com">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="description" content="Geonita Du Toit - Creative Business Architect bridging graphic design expertise with operational excellence for comprehensive business solutions">
    
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <script src="https://unpkg.com/feather-icons"></script>
    <script src="https://cdn.jsdelivr.net/npm/vanta@latest/dist/vanta.net.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700;900&family=Playfair+Display:wght@400;700&display=swap');
        
        .font-playfair {
            font-family: 'Playfair Display', serif;
        }
        
        .font-sans {
            font-family: 'Montserrat', sans-serif;
        }
        
        .skill-tag {
            background: linear-gradient(to right, #cffafe, #ccfbf1);
            color: #0e7490;
            padding: 0.25rem 0.75rem;
            border-radius: 9999px;
            font-size: 0.875rem;
            font-weight: 500;
        }
        
        .timeline-item {
            position: relative;
            padding-left: 2rem;
            margin-bottom: 2rem;
        }
        
        .timeline-item::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            width: 2px;
            background: linear-gradient(to bottom, #0d9488, #0f766e);
        }
        
        .timeline-item::after {
            content: '';
            position: absolute;
            left: -4px;
            top: 0;
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: linear-gradient(to right, #0d9488, #0f766e);
        }
        
        .career-timeline {
            max-height: 600px;
            overflow-y: auto;
            padding-right: 1rem;
        }
        
        .career-timeline::-webkit-scrollbar {
            width: 6px;
        }
        
        .career-timeline::-webkit-scrollbar-track {
            background: #f1f1f1;
            border-radius: 10px;
        }
        
        .career-timeline::-webkit-scrollbar-thumb {
            background: #0d9488;
            border-radius: 10px;
        }
        
        .hidden-jobs {
            display: none;
        }
        
        .show-more-btn, .show-less-btn {
            transition: all 0.3s ease;
        }
    </style>
</head>
<body class="font-sans bg-gradient-to-br from-gray-50 to-gray-100">
    <!-- Navigation -->
    <nav class="bg-white shadow-sm fixed w-full z-50">
        <div class="container mx-auto px-6 py-4">
            <div class="flex justify-between items-center">
                <a href="#" class="text-xl font-bold text-gray-800 font-playfair">Geonita Du Toit</a>
                <div class="hidden md:flex space-x-8">
                    <a href="#hero" class="text-gray-600 hover:text-cyan-600 transition-colors">Home</a>
                    <a href="#skills" class="text-gray-600 hover:text-cyan-600 transition-colors">Skills</a>
                    <a href="#career-timeline" class="text-gray-600 hover:text-cyan-600 transition-colors">Career Timeline</a>
                    <a href="#experience" class="text-gray-600 hover:text-cyan-600 transition-colors">Experience</a>
                    <a href="#contact" class="text-gray-600 hover:text-cyan-600 transition-colors">Contact</a>
                </div>
                <button class="md:hidden text-gray-600">
                    <i data-feather="menu"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="hero" class="relative overflow-hidden pt-20">
        <div class="vanta-bg absolute inset-0 z-0"></div>
        <div class="container mx-auto px-6 py-24 md:py-32 relative z-10">
            <div class="max-w-4xl mx-auto text-center">
                <h1 class="text-5xl md:text-7xl font-bold text-gray-800 mb-6 font-playfair">
                    <span class="text-transparent bg-clip-text bg-gradient-to-r from-cyan-600 to-teal-500">Geonita Du Toit</span>
                </h1>
                <p class="text-xl md:text-2xl text-gray-600 mb-8 max-w-2xl mx-auto">
                    Bridging <span class="font-semibold text-cyan-600">creative vision</span> with <span class="font-semibold text-teal-500">operational excellence</span> to build impactful solutions
                </p>
                <div class="flex flex-wrap justify-center gap-4">
                    <a href="#contact" class="px-8 py-3 bg-gradient-to-r from-cyan-600 to-teal-500 text-white rounded-full font-semibold hover:shadow-lg transition-all duration-300 transform hover:scale-105">
                        Let's Connect
                    </a>
                    <a href="#career-timeline" class="px-8 py-3 border-2 border-cyan-600 text-cyan-600 rounded-full font-semibold hover:bg-cyan-50 transition-all duration-300">
                        View Career Timeline
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Value Proposition -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto text-center mb-12">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4 font-playfair">The Creative-Operational Advantage</h2>
                <p class="text-lg text-gray-600">Unique dual expertise in Graphic Design and Business Administration that delivers exceptional results</p>
            </div>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-gray-50 p-8 rounded-xl hover:shadow-lg transition-all duration-300">
                    <div class="w-14 h-14 bg-gradient-to-r from-cyan-100 to-teal-100 rounded-lg flex items-center justify-center mb-4">
                        <i data-feather="layers" class="text-cyan-600"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-3">Integrated Solutions</h3>
                    <p class="text-gray-600">Combining design thinking with operational strategy for comprehensive business solutions</p>
                </div>
                <div class="bg-gray-50 p-8 rounded-xl hover:shadow-lg transition-all duration-300">
                    <div class="w-14 h-14 bg-gradient-to-r from-cyan-100 to-teal-100 rounded-lg flex items-center justify-center mb-4">
                        <i data-feather="trending-up" class="text-cyan-600"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-3">Performance Driven</h3>
                    <p class="text-gray-600">Proven track record of optimizing processes and driving measurable results</p>
                </div>
                <div class="bg-gray-50 p-8 rounded-xl hover:shadow-lg transition-all duration-300">
                    <div class="w-14 h-14 bg-gradient-to-r from-cyan-100 to-teal-100 rounded-lg flex items-center justify-center mb-4">
                        <i data-feather="compass" class="text-cyan-600"></i>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-3">Adaptive Expertise</h3>
                    <p class="text-gray-600">Successfully applied core skills across diverse industries for maximum impact</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Core Competencies -->
    <section id="skills" class="py-16 bg-gradient-to-br from-cyan-50 to-teal-50">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto text-center mb-12">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4 font-playfair">Core Competencies</h2>
                <p class="text-lg text-gray-600">A versatile skill set that bridges creative and business domains</p>
            </div>
            <div class="grid md:grid-cols-2 gap-8 max-w-5xl mx-auto">
                <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
                    <h3 class="text-xl font-bold text-cyan-700 mb-4 flex items-center">
                        <i data-feather="pen-tool" class="mr-2"></i> Graphic Design & Multimedia
                    </h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="skill-tag">Adobe Photoshop</span>
                        <span class="skill-tag">Corel Draw</span>
                        <span class="skill-tag">Adobe Acrobat</span>
                        <span class="skill-tag">PowerPoint</span>
                        <span class="skill-tag">Concept Design</span>
                        <span class="skill-tag">Branding</span>
                        <span class="skill-tag">Marketing Material</span>
                        <span class="skill-tag">Web Shop Management</span>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
                    <h3 class="text-xl font-bold text-cyan-700 mb-4 flex items-center">
                        <i data-feather="briefcase" class="mr-2"></i> Business & Office Management
                    </h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="skill-tag">Project Control</span>
                        <span class="skill-tag">Account Management</span>
                        <span class="skill-tag">Budgeting</span>
                        <span class="skill-tag">Procurement</span>
                        <span class="skill-tag">Stock Control</span>
                        <span class="skill-tag">System Implementation</span>
                        <span class="skill-tag">Workflow Optimization</span>
                        <span class="skill-tag">PA/EA Support</span>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
                    <h3 class="text-xl font-bold text-cyan-700 mb-4 flex items-center">
                        <i data-feather="dollar-sign" class="mr-2"></i> Financial Administration
                    </h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="skill-tag">Invoicing</span>
                        <span class="skill-tag">Debtors & Creditors</span>
                        <span class="skill-tag">Petty Cash</span>
                        <span class="skill-tag">Bank Reconciliations</span>
                        <span class="skill-tag">VAT Calculations</span>
                        <span class="skill-tag">Payroll</span>
                        <span class="skill-tag">Sage/Xero/Pastel</span>
                        <span class="skill-tag">SARS Compliance</span>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
                    <h3 class="text-xl font-bold text-cyan-700 mb-4 flex items-center">
                        <i data-feather="users" class="mr-2"></i> Client & Stakeholder Relations
                    </h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="skill-tag">Client Liaison</span>
                        <span class="skill-tag">Supplier Management</span>
                        <span class="skill-tag">Concierge Services</span>
                        <span class="skill-tag">Sales</span>
                        <span class="skill-tag">Marketing Initiatives</span>
                        <span class="skill-tag">Executive Support</span>
                        <span class="skill-tag">Professional Communication</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Career Timeline -->
    <section id="career-timeline" class="py-16 bg-white">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto text-center mb-12">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4 font-playfair">Career Timeline</h2>
                <p class="text-lg text-gray-600">A comprehensive journey through diverse roles and industries since matric</p>
            </div>
            <div class="max-w-5xl mx-auto">
                <div class="career-timeline">
                    <!-- Recent Jobs (Visible by default) -->
                    <div class="visible-jobs">
                        <!-- Timeline Items -->
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="book" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Tutor | The Rock Primary School (Noah's Ark Children's Home)</h3>
                                    <p class="text-gray-600">(2025 Jan – Present)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="code" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Facilitator | StimuZone</h3>
                                    <p class="text-gray-600">(2024 May – 2024 August)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="dollar-sign" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Junior Bookkeeper | Southern African Wildlife College</h3>
                                    <p class="text-gray-600">(2022 March – 2024 April)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="home" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Manager | Cheerio Gardens</h3>
                                    <p class="text-gray-600">(2021 August – 2022 February)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="pen-tool" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Various Freelancing</h3>
                                    <p class="text-gray-600">(2019 May – 2021 July)</p>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Hidden Jobs (Will be shown when clicking "Show More") -->
                    <div id="hiddenJobs" class="hidden-jobs">
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="home" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Manager | Bramasole Guesthouse & Intersect Architects</h3>
                                    <p class="text-gray-600">(2017 May – 2019 May)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="briefcase" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Project Controller / Account Manager | Yellow Collar</h3>
                                    <p class="text-gray-600">(2016 Nov – 2017 Apr)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="users" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Branch Manager | Stone Lifestyle</h3>
                                    <p class="text-gray-600">(2014 Oct – 2016 Oct)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="users" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Client Liaison Officer | Village Stone Garden & Décor Centre / Pots & Ponds / Kohen Ministries SA</h3>
                                    <p class="text-gray-600">(2012 Mar – 2014 Sept)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="briefcase" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Office Manager | Exell Technologies / A4C (Adventures4Christ)</h3>
                                    <p class="text-gray-600">(2011 Apr – 2012 Feb)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="briefcase" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Admin Manager | CA Young Valuations</h3>
                                    <p class="text-gray-600">(2010 Feb – 2011 Mar)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="home" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">PA | Pretoria Executive Cottages</h3>
                                    <p class="text-gray-600">(2009 Aug – 2010 Jan)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="briefcase" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Sales Assistant | AIDA</h3>
                                    <p class="text-gray-600">(2007 Dec – 2008 Sep)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="trending-up" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">Project Controller | Eskom</h3>
                                    <p class="text-gray-600">(2007 Jun – 2007 Nov)</p>
                                </div>
                            </div>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="flex items-start mb-4">
                                <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                                    <i data-feather="briefcase" class="text-cyan-600"></i>
                                </div>
                                <div>
                                    <h3 class="text-xl font-bold text-gray-800">PA / Admin Support | Eskom</h3>
                                    <p class="text-gray-600">(2005 Jul – 2007 May)</p>
                                </div>
                            </div>
                        </div>
                        
                        <!-- Additional older roles would continue here -->
                    </div>
                </div>
                <div class="text-center mt-8">
                    <button id="showMoreBtn" class="px-6 py-3 bg-gradient-to-r from-cyan-600 to-teal-500 text-white rounded-full font-semibold hover:shadow-lg transition-all duration-300 transform hover:scale-105 show-more-btn">
                        Show More Career History
                    </button>
                    <button id="showLessBtn" class="px-6 py-3 bg-gradient-to-r from-cyan-600 to-teal-500 text-white rounded-full font-semibold hover:shadow-lg transition-all duration-300 transform hover:scale-105 show-less-btn hidden">
                        Show Less
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Professional Experience -->
    <section id="experience" class="py-16 bg-gradient-to-br from-cyan-50 to-teal-50">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto text-center mb-12">
                <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4 font-playfair">Professional Experience</h2>
                <p class="text-lg text-gray-600">Detailed overview of the most recent 5 positions</p>
            </div>
            <div class="max-w-5xl mx-auto">
                <!-- Experience Item 1 -->
                <div class="mb-12 bg-white p-8 rounded-xl shadow-sm">
                    <div class="flex items-start mb-4">
                        <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                            <i data-feather="book" class="text-cyan-600"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold text-gray-800">Tutor | The Rock Primary School (Noah's Ark Children's Home)</h3>
                            <p class="text-gray-600">(2025 Jan – Present)</p>
                        </div>
                    </div>
                    <div class="pl-16">
                        <ul class="space-y-3">
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Presenting Afrikaans FAL for Gr 1–7 learners</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Providing additional lessons (aiding) for Gr 1-9</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Freelance: CVK Boerdery - Invoice capturing & billing (Zero), SARS Employee tax certificates, AA Payment allocation, Stock capturing, Diesel usage recon</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Freelance: Various marketing aids, Excel spreadsheet & document designs</p>
                            </li>
                        </ul>
                    </div>
                </div>
                
                <!-- Experience Item 2 -->
                <div class="mb-12 bg-white p-8 rounded-xl shadow-sm">
                    <div class="flex items-start mb-4">
                        <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                            <i data-feather="code" class="text-cyan-600"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold text-gray-800">Facilitator | StimuZone</h3>
                            <p class="text-gray-600">(2024 May – 2024 August)</p>
                        </div>
                    </div>
                    <div class="pl-16">
                        <ul class="space-y-3">
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Presenting computer Literacy, Coding & Robotics lessons for Gr RR - 7</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Teaching at five alternative schools</p>
                            </li>
                        </ul>
                    </div>
                </div>
                
                <!-- Experience Item 3 -->
                <div class="mb-12 bg-white p-8 rounded-xl shadow-sm">
                    <div class="flex items-start mb-4">
                        <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                            <i data-feather="dollar-sign" class="text-cyan-600"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold text-gray-800">Junior Bookkeeper | Southern African Wildlife College</h3>
                            <p class="text-gray-600">(2022 March – 2024 April)</p>
                        </div>
                    </div>
                    <div class="pl-16">
                        <ul class="space-y-3">
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Managed full bookkeeping cycle for the Ranger Camp, including processing supplier invoices, monthly stock-takes, and inventory valuation</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Reconciled petty cash, updated debtor reports, and prepared VAT apportionment data, ensuring full audit compliance</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Courses: RRU (NQF 5), Holistic Decision Making, Inner Leadership Training</p>
                            </li>
                        </ul>
                    </div>
                </div>
                
                <!-- Experience Item 4 -->
                <div class="mb-12 bg-white p-8 rounded-xl shadow-sm">
                    <div class="flex items-start mb-4">
                        <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                            <i data-feather="home" class="text-cyan-600"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold text-gray-800">Manager | Cheerio Gardens</h3>
                            <p class="text-gray-600">(2021 August – 2022 February)</p>
                        </div>
                    </div>
                    <div class="pl-16">
                        <ul class="space-y-3">
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Managed the "Africamps" glamping operation, handling all reservations via Nightsbridge and ensuring a premium guest experience</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Streamlined processes for block wedding bookings and special occasion hampers</p>
                            </li>
                        </ul>
                    </div>
                </div>
                
                <!-- Experience Item 5 - REPLACED Various Freelancing with Bramasole -->
                <div class="mb-12 bg-white p-8 rounded-xl shadow-sm">
                    <div class="flex items-start mb-4">
                        <div class="bg-gradient-to-r from-cyan-100 to-teal-100 p-3 rounded-lg mr-4">
                            <i data-feather="home" class="text-cyan-600"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold text-gray-800">Manager | Bramasole Guesthouse & Intersect Architects</h3>
                            <p class="text-gray-600">(2017 May – 2019 May)</p>
                        </div>
                    </div>
                    <div class="pl-16">
                        <ul class="space-y-3">
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Managed all aspects of a luxury guesthouse, resulting in positive reviews on Booking.com, Travel Ground, etc.</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Increased revenue through strategic upselling of dinners, tours, and massages</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Provided comprehensive administrative management for the architectural firm and its interior design division</p>
                            </li>
                            <li class="flex">
                                <div class="flex-shrink-0 mt-1 mr-3">
                                    <div class="w-2 h-2 bg-cyan-500 rounded-full"></div>
                                </div>
                                <p class="text-gray-700">Coordinated staff, managed budgets, and oversaw maintenance and significant building projects</p>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-16 bg-gradient-to-br from-cyan-600 to-teal-500 text-white">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto text-center mb-12">
                <h2 class="text-3xl md:text-4xl font-bold mb-4 font-playfair">Let's Create Something Together</h2>
                <p class="text-lg opacity-90">Ready to discuss how my unique combination of skills can benefit your organization?</p>
            </div>
            <div class="grid md:grid-cols-2 gap-8 max-w-5xl mx-auto">
                <div>
                    <div class="flex items-start mb-6">
                        <div class="bg-white bg-opacity-20 p-3 rounded-lg mr-4">
                            <i data-feather="mail" class="text-white"></i>
                        </div>
                        <div>
                            <h3 class="text-lg font-semibold mb-1">Email</h3>
                            <a href="mailto:geo.limitless@gmail.com" class="opacity-90 hover:underline">geo.limitless@gmail.com</a>
                        </div>
                    </div>
                    <div class="flex items-start mb-6">
                        <div class="bg-white bg-opacity-20 p-3 rounded-lg mr-4">
                            <i data-feather="phone" class="text-white"></i>
                        </div>
                        <div>
                            <h3 class="text-lg font-semibold mb-1">Phone</h3>
                            <a href="tel:0647506235" class="opacity-90 hover:underline">064 750 6235</a>
                        </div>
                    </div>
                    <div class="flex items-start mb-6">
                        <div class="bg-white bg-opacity-20 p-3 rounded-lg mr-4">
                            <i data-feather="map-pin" class="text-white"></i>
                        </div>
                        <div>
                            <h3 class="text-lg font-semibold mb-1">Location</h3>
                            <p class="opacity-90">Tzaneen, South Africa</p>
                        </div>
                    </div>
                </div>
                <div>
                    <form class="space-y-4">
                        <div>
                            <label for="name" class="block mb-1 font-medium">Your Name</label>
                            <input type="text" id="name" class="w-full px-4 py-2 rounded-lg bg-white bg-opacity-20 border border-white border-opacity-30 focus:outline-none focus:ring-2 focus:ring-white">
                        </div>
                        <div>
                            <label for="email" class="block mb-1 font-medium">Your Email</label>
                            <input type="email" id="email" class="w-full px-4 py-2 rounded-lg bg-white bg-opacity-20 border border-white border-opacity-30 focus:outline-none focus:ring-2 focus:ring-white">
                        </div>
                        <div>
                            <label for="message" class="block mb-1 font-medium">Message</label>
                            <textarea id="message" rows="4" class="w-full px-4 py-2 rounded-lg bg-white bg-opacity-20 border border-white border-opacity-30 focus:outline-none focus:ring-2 focus:ring-white"></textarea>
                        </div>
                        <button type="submit" class="w-full px-6 py-3 bg-white text-cyan-600 font-semibold rounded-lg hover:bg-opacity-90 transition-all duration-300">
                            Send Message
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-4 md:mb-0">
                    <h3 class="text-xl font-bold font-playfair">Geonita Du Toit</h3>
                    <p class="text-gray-400">Creative Business Architect</p>
                </div>
                <div class="flex space-x-4">
                    <a href="#" class="text-gray-400 hover:text-white transition-colors">
                        <i data-feather="linkedin"></i>
                    </a>
                    <a href="#" class="text-gray-400 hover:text-white transition-colors">
                        <i data-feather="mail"></i>
                    </a>
                </div>
            </div>
            <div class="border-t border-gray-700 mt-6 pt-6 text-center text-gray-400">
                <p>&copy; 2025 Geonita Du Toit. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Initialize Feather Icons
        feather.replace();
        
        // Initialize Vanta.js background
        document.addEventListener('DOMContentLoaded', function() {
            if (document.querySelector('.vanta-bg')) {
                VANTA.NET({
                    el: ".vanta-bg",
                    mouseControls: true,
                    touchControls: true,
                    gyroControls: false,
                    minHeight: 200.00,
                    minWidth: 200.00,
                    scale: 1.00,
                    scaleMobile: 1.00,
                    color: 0x14b8a6, // Turquoise color
                    backgroundColor: 0xf8fafc,
                    points: 12.00,
                    maxDistance: 22.00,
                    spacing: 18.00
                });
            }
            
            // Show More/Less functionality for career timeline
            const showMoreBtn = document.getElementById('showMoreBtn');
            const showLessBtn = document.getElementById('showLessBtn');
            const hiddenJobs = document.getElementById('hiddenJobs');
            
            if (showMoreBtn && hiddenJobs) {
                showMoreBtn.addEventListener('click', function() {
                    hiddenJobs.classList.remove('hidden-jobs');
                    showMoreBtn.classList.add('hidden');
                    showLessBtn.classList.remove('hidden');
                });
            }
            
            if (showLessBtn && hiddenJobs) {
                showLessBtn.addEventListener('click', function() {
                    hiddenJobs.classList.add('hidden-jobs');
                    showLessBtn.classList.add('hidden');
                    showMoreBtn.classList.remove('hidden');
                    
                    // Scroll back to the top of the timeline section
                    document.getElementById('career-timeline').scrollIntoView({ behavior: 'smooth' });
                });
            }
            
            // Smooth scroll for anchor links
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    const targetId = this.getAttribute('href');
                    if (targetId === '#') return;
                    
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        window.scrollTo({
                            top: targetElement.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            });
            
            // Form submission handler
            const contactForm = document.querySelector('#contact form');
            if (contactForm) {
                contactForm.addEventListener('submit', function(e) {
                    e.preventDefault();
                    // Simple form validation
                    const name = document.getElementById('name').value;
                    const email = document.getElementById('email').value;
                    const message = document.getElementById('message').value;
                    
                    if (name && email && message) {
                        // In a real implementation, you would send this data to a server
                        alert('Thank you for your message! I will get back to you soon.');
                        contactForm.reset();
                    } else {
                        alert('Please fill in all fields.');
                    }
                });
            }
        });
    </script>
</body>
</html>
