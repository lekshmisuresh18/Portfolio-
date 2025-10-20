# Portfolio-

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lakshmi Suresh | AI/ICT Teacher Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap" rel="stylesheet">
    <style>
        /* Custom styles for professional aesthetic and better mobile feel */
        :root {
            --primary: #4f46e5; /* Indigo */
            --secondary: #10b981; /* Emerald */
            --dark: #1f2937; /* Dark Gray */
            --light: #f9fafb; /* Light Gray */
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--light);
            scroll-behavior: smooth;
        }
        .section-heading {
            color: var(--primary);
            font-weight: 800;
            font-size: 2rem;
            margin-bottom: 1.5rem;
            text-align: center;
        }
        /* Custom timeline line for mobile */
        .timeline-item::before {
            content: '';
            position: absolute;
            left: 0.5rem;
            top: 0;
            height: 100%;
            width: 4px;
            background-color: #e5e7eb;
            z-index: 1;
        }
        .timeline-point {
            position: absolute;
            left: 0;
            top: 0;
            width: 1.5rem;
            height: 1.5rem;
            background-color: var(--primary);
            border-radius: 50%;
            z-index: 10;
            transform: translateX(-50%);
        }
        /* Contact Form Button Styling */
        .submit-btn {
            background-color: var(--primary);
            transition: background-color 0.3s ease, transform 0.1s ease;
        }
        .submit-btn:hover {
            background-color: #6366f1; /* Lighter indigo */
            transform: translateY(-1px);
        }
    </style>
</head>

<body>

    <header class="sticky top-0 z-50 bg-white shadow-md">
        <nav class="container mx-auto px-4 sm:px-6 lg:px-8 py-3 flex justify-between items-center">
            <h1 class="text-2xl font-bold text-gray-800">Lakshmi Suresh</h1>
            <div class="space-x-4 flex">
                <a href="#about" class="text-gray-600 hover:text-indigo-600 transition duration-150">About</a>
                <a href="#projects" class="text-gray-600 hover:text-indigo-600 transition duration-150">Projects</a>
                <a href="#contact" class="text-gray-600 hover:text-indigo-600 transition duration-150">Contact</a>
            </div>
        </nav>
    </header>

    <section id="about" class="py-16 md:py-24 bg-white">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 max-w-4xl text-center">
            <img 
                src="https://placehold.co/128x128/4f46e5/ffffff?text=LS" 
                alt="Professional Headshot of Lakshmi Suresh" 
                class="w-32 h-32 rounded-full mx-auto mb-6 ring-4 ring-indigo-200 object-cover"
            >
            <h2 class="text-4xl sm:text-5xl font-extrabold text-gray-900 mb-4 leading-tight">
                Lakshmi Suresh: <span class="text-indigo-600">AI/ICT Teacher</span>
            </h2>
            <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">
                Enthusiastic ICT/AI educator with 4+ years of experience teaching Grades 9-12 and higher education. Skilled in Python, Machine Learning, and AI tools, with a proven ability to create engaging lessons and support diverse learning needs. Committed to fostering a collaborative, tech-driven classroom and helping students reach their full potential.
            </p>
            <div class="flex justify-center space-x-4">
                <a href="#projects" class="px-6 py-3 bg-indigo-600 text-white font-semibold rounded-lg shadow-lg hover:bg-indigo-700 transition duration-300">
                    View Portfolio
                </a>
                <a href="mailto:lakshmiisureshh@gmail.com" class="px-6 py-3 bg-gray-200 text-gray-800 font-semibold rounded-lg shadow-md hover:bg-gray-300 transition duration-300">
                    Get In Touch
                </a>
            </div>
            
            <div class="mt-12 grid grid-cols-3 gap-4 text-center border-t pt-8 border-gray-100">
                <div>
                    <p class="text-4xl font-bold text-indigo-600">4+</p>
                    <p class="text-sm text-gray-500">Years Educator Experience</p>
                </div>
                <div>
                    <p class="text-4xl font-bold text-indigo-600">10+</p>
                    <p class="text-sm text-gray-500">Capstone Projects Mentored</p>
                </div>
                <div>
                    <p class="text-4xl font-bold text-indigo-600">90%+</p>
                    <p class="text-sm text-gray-500">Avg. Student Success Rate</p>
                </div>
            </div>
        </div>
    </section>

    <section id="skills" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 max-w-4xl">
            <h3 class="section-heading">Technical Skills</h3>
            <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-6">
                <div class="bg-white p-4 rounded-xl shadow-lg border border-gray-200 text-center hover:shadow-xl transition duration-300">
                    <div class="text-3xl text-yellow-600 mb-2">🐍</div>
                    <p class="font-semibold text-gray-800">Python & AI</p>
                    <p class="text-xs text-gray-500">ML Concepts, Jupyter, Colab</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-lg border border-gray-200 text-center hover:shadow-xl transition duration-300">
                    <div class="text-3xl text-red-500 mb-2">🧠</div>
                    <p class="font-semibold text-gray-800">ML Frameworks</p>
                    <p class="text-xs text-gray-500">TensorFlow, Keras, Scikit-learn</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-lg border border-gray-200 text-center hover:shadow-xl transition duration-300">
                    <div class="text-3xl text-green-700 mb-2">👨‍🏫</div>
                    <p class="font-semibold text-gray-800">EdTech Platforms</p>
                    <p class="text-xs text-gray-500">Google Classroom, MS Teams, Zoom</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-lg border border-gray-200 text-center hover:shadow-xl transition duration-300">
                    <div class="text-3xl text-blue-700 mb-2">🌐</div>
                    <p class="font-semibold text-gray-800">Core Programming</p>
                    <p class="text-xs text-gray-500">HTML, CSS, SQL, C/C++</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-lg border border-gray-200 text-center hover:shadow-xl transition duration-300">
                    <div class="text-3xl text-indigo-500 mb-2">📚</div>
                    <p class="font-semibold text-gray-800">Curriculum & Pedagogy</p>
                    <p class="text-xs text-gray-500">21st Century Pedagogy, Assessment</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow-lg border border-gray-200 text-center hover:shadow-xl transition duration-300">
                    <div class="text-3xl text-orange-500 mb-2">📊</div>
                    <p class="font-semibold text-gray-800">Data Analysis Tools</p>
                    <p class="text-xs text-gray-500">Orange Data Mining, IBM SkillsBuild</p>
                </div>
            </div>
        </div>
    </section>

    <section id="experience" class="py-16">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 max-w-4xl">
            <h3 class="section-heading">Experience Timeline</h3>
            
            <div class="space-y-12 md:space-y-20 relative">
                <div class="timeline-item relative pl-8 md:pl-16 pb-12">
                    <div class="timeline-point hidden md:block" aria-hidden="true"></div>
                    <div class="bg-white p-6 rounded-xl shadow-2xl border border-indigo-100 hover:shadow-indigo-300/50 transition duration-300">
                        <p class="text-sm font-semibold text-indigo-600 mb-1">04/2025 – Present</p>
                        <h4 class="text-xl font-bold text-gray-900">AI Teacher/ ICT Teacher & Assessment coordinator</h4>
                        <p class="text-md text-gray-700 mb-3">Al-Ameen International Public School | Kerala, India</p>
                        <ul class="list-disc list-outside space-y-1 text-gray-600 pl-5 text-sm">
                            <li>Deliver engaging AI and ICT lessons for Grades 9-12, aligned with standards and real-world applications.</li>
                            <li>Teach Python, AI, Digital Literacy, and Orange Data Mining, integrating ML concepts and interactive platforms.</li>
                            <li>Design lesson plans, assessments, and project-based activities to build conceptual understanding and problem-solving skills.</li>
                            <li>Adapt teaching methods to support diverse learning needs and provide individual academic guidance.</li>
                            <li>Mentor Grade 12 students in capstone projects, AI model development, and practical applications.</li>
                            <li>Organize school events promoting technology integration and AI awareness.</li>
                        </ul>
                    </div>
                </div>

                <div class="timeline-item relative pl-8 md:pl-16 pb-12">
                    <div class="timeline-point hidden md:block" aria-hidden="true"></div>
                    <div class="bg-white p-6 rounded-xl shadow-2xl border border-indigo-100 hover:shadow-indigo-300/50 transition duration-300">
                        <p class="text-sm font-semibold text-indigo-600 mb-1">06/2023 – 03/2025</p>
                        <h4 class="text-xl font-bold text-gray-900">Computer Science Teacher / AI Teacher</h4>
                        <p class="text-md text-gray-700 mb-3">Sree Gokulam Public School | Kozhikode, India</p>
                        <ul class="list-disc list-outside space-y-1 text-gray-600 pl-5 text-sm">
                            <li>Taught Computer Science and AI to Grades 9-12 students.</li>
                            <li>Utilized platforms like Google Classroom for lesson delivery and assessment.</li>
                            <li>Integrated technology and AI tools to enhance student learning and practical skills.</li>
                            <li>Guided students in technical projects and applied problem-solving activities.</li>
                        </ul>
                    </div>
                </div>

                <div class="timeline-item relative pl-8 md:pl-16 pb-12">
                    <div class="timeline-point hidden md:block" aria-hidden="true"></div>
                    <div class="bg-white p-6 rounded-xl shadow-2xl border border-indigo-100 hover:shadow-indigo-300/50 transition duration-300">
                        <p class="text-sm font-semibold text-indigo-600 mb-1">2013 – 2017</p>
                        <h4 class="text-xl font-bold text-gray-900">B.S. Computer Science (Placeholder)</h4>
                        <p class="text-md text-gray-700 mb-3">University of Washington | Seattle, WA</p>
                        <p class="text-gray-600 text-sm">Concentration in Data Structures and Algorithms. Graduated with Honors.</p>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-8">
                <a href="#" class="inline-block px-8 py-3 text-sm font-medium text-white bg-indigo-500 rounded-lg hover:bg-indigo-600 transition duration-300 shadow-md">
                    Download Full CV (PDF)
                </a>
            </div>
        </div>
    </section>

    <section id="projects" class="py-16 bg-gray-50">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 max-w-6xl">
            <h3 class="section-heading">Featured Projects</h3>
            <p class="text-center text-gray-600 mb-12 max-w-3xl mx-auto">
                These projects highlight my expertise in building scalable, real-world applications and leading technical initiatives.
            </p>

            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-white rounded-xl shadow-2xl overflow-hidden hover:shadow-indigo-300/50 transition duration-300 border border-gray-100">
                    <img 
                        src="https://placehold.co/600x400/10b981/ffffff?text=STUDENT+AI+MODEL" 
                        alt="Image of AI Model Project" 
                        class="w-full h-48 object-cover"
                    >
                    <div class="p-6">
                        <h4 class="text-xl font-bold text-gray-900 mb-2">Student Capstone Project: AI Health Predictor</h4>
                        <p class="text-gray-600 text-sm mb-4">
                            Mentored a Grade 12 team in developing a Python-based machine learning model using Scikit-learn to predict disease risk based on patient data. Focus on data cleaning and model evaluation.
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <span class="text-xs font-medium bg-indigo-100 text-indigo-800 px-2.5 py-0.5 rounded-full">Python</span>
                            <span class="text-xs font-medium bg-green-100 text-green-800 px-2.5 py-0.5 rounded-full">Scikit-learn</span>
                            <span class="text-xs font-medium bg-yellow-100 text-yellow-800 px-2.5 py-0.5 rounded-full">Mentorship</span>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-2xl overflow-hidden hover:shadow-indigo-300/50 transition duration-300 border border-gray-100">
                    <img src="https://placehold.co/600x400/4f46e5/ffffff?text=CURRICULUM+DESIGN" alt="Image of Curriculum Design Project" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h4 class="text-xl font-bold text-gray-900 mb-2">Curriculum Overhaul: Digital Literacy & Safety</h4>
                        <p class="text-gray-600 text-sm mb-4">
                            Designed and implemented a full-year curriculum for Grade 9 focusing on digital citizenship, cyber safety, and ethical AI usage, resulting in a 25% increase in student performance on related assessments.
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <span class="text-xs font-medium bg-indigo-100 text-indigo-800 px-2.5 py-0.5 rounded-full">Curriculum Design</span>
                            <span class="text-xs font-medium bg-green-100 text-green-800 px-2.5 py-0.5 rounded-full">Pedagogy</span>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-xl shadow-2xl overflow-hidden hover:shadow-indigo-300/50 transition duration-300 border border-gray-100">
                    <img src="https://placehold.co/600x400/f59e0b/ffffff?text=EDTECH+INTEGRATION" alt="Image of EdTech Integration Project" class="w-full h-48 object-cover">
                    <div class="p-6">
                        <h4 class="text-xl font-bold text-gray-900 mb-2">EdTech Integration: Interactive Grading System</h4>
                        <p class="text-gray-600 text-sm mb-4">
                            Developed a custom Google Sheets/App Script solution to automate grading feedback and track student progress in real-time for all ICT/AI classes, saving 5+ hours of administrative time per week.
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <span class="text-xs font-medium bg-indigo-100 text-indigo-800 px-2.5 py-0.5 rounded-full">Automation</span>
                            <span class="text-xs font-medium bg-green-100 text-green-800 px-2.5 py-0.5 rounded-full">App Script</span>
                        </div>
                    </div>
                </div>

            </div>
            
        </div>
    </section>

    <section id="contact" class="py-16 md:py-24 bg-white">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 max-w-2xl">
            <h3 class="section-heading">Get In Touch</h3>
            <p class="text-center text-gray-600 mb-8">
                I'm currently seeking new teaching opportunities or collaborations. Feel free to send a message!
            </p>

            <form action="#" method="POST" class="space-y-6 bg-gray-50 p-8 rounded-xl shadow-lg border border-gray-100">
                <div>
                    <label for="name" class="block text-sm font-medium text-gray-700">Name</label>
                    <input type="text" name="name" id="name" required class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-indigo-500 focus:border-indigo-500">
                </div>
                <div>
                    <label for="email" class="block text-sm font-medium text-gray-700">Email</label>
                    <input type="email" name="email" id="email" required class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-indigo-500 focus:border-indigo-500">
                </div>
                <div>
                    <label for="message" class="block text-sm font-medium text-gray-700">Message</label>
                    <textarea name="message" id="message" rows="4" required class="mt-1 block w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-indigo-500 focus:border-indigo-500"></textarea>
                </div>
                <div class="flex justify-center">
                    <button type="submit" class="submit-btn w-full sm:w-auto px-8 py-3 text-white font-semibold rounded-lg shadow-xl">
                        Send Message
                    </button>
                </div>
            </form>
            
            <div class="mt-8 text-center">
                <p class="text-gray-500">Or reach me directly at:</p>
                <p class="text-lg font-medium text-gray-800">lakshmiisureshh@gmail.com</p>
            </div>
        </div>
    </section>


    <footer class="bg-gray-800 text-white py-8">
        <div class="container mx-auto px-4 text-center text-sm">
            <p>&copy; 2025 Lakshmi Suresh. All rights reserved.</p>
            <p class="mt-2">Built with Tailwind CSS.</p>
        </div>
    </footer>

</body>
</html>
