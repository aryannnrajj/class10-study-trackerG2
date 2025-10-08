[study tracker.html.html](https://github.com/user-attachments/files/22771540/study.tracker.html.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Study with JETU - Class 10 Exam Prep Tracker</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&family=Roboto:wght@300;400&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root { --primary: #007bff; --accent: #28a745; --bg: #f8f9fa; --card: white; --text: #333; --border: #dee2e6; }
        body { font-family: 'Roboto', sans-serif; margin: 0; padding: 0; background: linear-gradient(135deg, #e3f2fd, #f0f8ff); color: var(--text); }
        header { background: linear-gradient(135deg, var(--primary), #0056b3); color: white; padding: 20px; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .logo { font-family: 'Poppins', sans-serif; font-size: 2.5em; font-weight: 600; margin: 0; }
        .logo i { font-size: 1.2em; margin-right: 10px; color: var(--accent); }
        .subtitle { font-size: 1.1em; opacity: 0.9; margin: 5px 0 0; }
        .sidebar { position: fixed; left: 0; top: 120px; width: 250px; height: calc(100% - 120px); background: var(--card); box-shadow: 2px 0 10px rgba(0,0,0,0.05); overflow-y: auto; transition: transform 0.3s; z-index: 1000; }
        .sidebar ul { list-style: none; padding: 0; margin: 0; }
        .sidebar li { padding: 15px 20px; cursor: pointer; border-bottom: 1px solid var(--border); transition: background 0.3s; }
        .sidebar li:hover, .sidebar li.active { background: var(--primary); color: white; }
        .sidebar li i { margin-right: 10px; width: 20px; }
        main { margin-left: 250px; padding: 20px; min-height: 100vh; }
        .container { max-width: 1400px; margin: 0 auto; }
        h1 { font-family: 'Poppins', sans-serif; text-align: center; color: var(--primary); margin: 20px 0; }
        .overall-progress { background: var(--card); border-radius: 10px; padding: 20px; margin-bottom: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); text-align: center; }
        .progress-bar { background: #e9ecef; height: 20px; border-radius: 10px; overflow: hidden; margin: 10px 0; }
        .progress-fill { height: 100%; background: linear-gradient(90deg, var(--accent), #20c997); transition: width 0.3s; border-radius: 10px; }
        .task-header, .chapter-grid { display: grid; grid-template-columns: 250px repeat(auto-fit, minmax(180px, 1fr)); gap: 1px; background: var(--border); margin-bottom: 10px; }
        .chapter-header { background: linear-gradient(135deg, #6c757d, #495057); color: white; padding: 15px; text-align: center; font-weight: 600; border-radius: 8px 0 0 8px; }
        .task-header .chapter-header { border-radius: 0 8px 8px 0; }
        .task-cell { background: var(--card); padding: 15px; display: flex; flex-direction: column; align-items: center; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); transition: transform 0.2s, box-shadow 0.2s; }
        .task-cell:hover { transform: translateY(-2px); box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        .task-cell input[type="checkbox"] { transform: scale(1.5); margin-bottom: 10px; accent-color: var(--primary); cursor: pointer; }
        .task-cell input[type="number"] { width: 50px; margin: 5px; padding: 5px; border: 1px solid var(--border); border-radius: 4px; text-align: center; }
        .time-display { font-size: 0.9em; color: var(--accent); font-weight: 600; margin-top: 5px; }
        .task-cell label { font-size: 11px; text-align: center; color: #666; margin-top: 5px; }
        .subject-progress { background: var(--card); border-radius: 10px; padding: 15px; margin-top: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
        .controls { text-align: center; margin: 20px 0; }
        button { background: var(--primary); color: white; border: none; padding: 10px 20px; border-radius: 5px; cursor: pointer; margin: 0 5px; transition: background 0.3s; font-family: 'Roboto', sans-serif; }
        button:hover { background: #0056b3; }
        button.secondary { background: #6c757d; }
        button.secondary:hover { background: #545b62; }
        footer { background: #343a40; color: white; text-align: center; padding: 10px; margin-top: 40px; }
        /* Mobile Responsive */
        @media (max-width: 768px) {
            .sidebar { transform: translateX(-100%); position: relative; width: 100%; height: auto; top: 0; }
            .sidebar.open { transform: translateX(0); }
            main { margin-left: 0; }
            .task-header, .chapter-grid { grid-template-columns: 1fr; }
            .logo { font-size: 2em; }
        }
        .menu-toggle { display: none; background: var(--primary); color: white; border: none; padding: 10px; cursor: pointer; font-size: 1.2em; }
        @media (max-width: 768px) { .menu-toggle { display: block; position: fixed; top: 120px; left: 10px; z-index: 1001; } }
    </style>
</head>
<body>
    <header>
        <h1 class="logo"><i class="fas fa-graduation-cap"></i>Study with JETU</h1>
        <p class="subtitle">Class 10 Exam Preparation Tracker</p>
    </header>

    <button class="menu-toggle" onclick="toggleSidebar()"><i class="fas fa-bars"></i></button>

    <nav class="sidebar" id="sidebar">
        <ul>
            <li onclick="loadSubject('maths')" class="active"><i class="fas fa-calculator"></i>Maths</li>
            <li onclick="loadSubject('science')"><i class="fas fa-flask"></i>Science</li>
            <li onclick="loadSubject('social')"><i class="fas fa-globe"></i>Social Science</li>
            <li onclick="loadSubject('english')"><i class="fas fa-book"></i>English</li>
            <li onclick="loadSubject('hindi')"><i class="fas fa-font"></i>Hindi</li>
        </ul>
    </nav>

    <main>
        <div class="container">
            <div class="overall-progress" id="overall-progress">
                <h3>Overall Progress</h3>
                <div class="progress-bar"><div class="progress-fill" id="overall-fill" style="width: 0%;"></div></div>
                <p id="overall-text">0% Complete (0/Total Tasks)</p>
            </div>

            <h1 id="subject-title">Maths Preparation Tracker</h1>
            <div id="task-header" class="task-header"></div>
            <div id="chapter-grid" class="chapter-grid"></div>
            <div class="subject-progress">
                <h4>Subject Progress</h4>
                <div class="progress-bar"><div class="progress-fill" id="subject-fill" style="width: 0%;"></div></div>
                <p id="subject-text">0% Complete (0/Tasks) | Total Time: 0h 0m</p>
            </div>

            <div class="controls">
                <button onclick="exportProgress()">Export Progress</button>
                <button class="secondary" onclick="document.getElementById('importFile').click();">Import Progress</button>
                <input type="file" id="importFile" style="display:none;" accept=".json" onchange="importProgress(event)">
                <button class="secondary" onclick="resetSubject()">Reset Current Subject</button>
                <button class="secondary" onclick="resetAll()">Reset All</button>
            </div>
        </div>
    </main>

    <footer>
        <p>&copy; 2023 Study with JETU. Track your prep, stay organized! Tip: Set daily goals for chapters.</p>
    </footer>

    <script>
        console.log('Study with JETU App loading...');

        // Data for subjects (customize here - organized with comments)
        const subjects = {
            maths: {
                title: 'Maths',
                icon: 'fas fa-calculator',
                tasks: ['NCERT', 'RS Aggarwal', 'PYQs'],
                chapters: [
                    'Real Numbers', 'Polynomials', 'Pair of Linear Equations', 'Quadratic Equations', 'Arithmetic Progressions',
                    'Triangles', 'Coordinate Geometry', 'Trigonometry', 'Circles', 'Constructions',
                    'Areas Related to Circles', 'Surface Areas & Volumes', 'Statistics', 'Probability'
                ]
            },
            science: {
                title: 'Science',
                icon: 'fas fa-flask',
                tasks: ['NCERT', 'Exemplar', 'PYQs'],
                chapters: [
                    'Chemical Reactions', 'Acids/Bases/Salts', 'Metals/Non-Metals', 'Carbon Compounds', 'Life Processes',
                    'Control & Coordination', 'Reproduction', 'Heredity', 'Our Environment', 'Electricity',
                    'Magnetic Effects', 'Light', 'Human Eye', 'Sources of Energy'
                ]
            },
            social: {
                title: 'Social Science',
                icon: 'fas fa-globe',
                tasks: ['NCERT', 'Map Work', 'PYQs'],
                chapters: [
                    'Nationalism in Europe/India', 'Nationalism in Indo-China', 'Making of Global World', 'Age of Industrialization', 'Print Culture',
                    'Resources & Development', 'Forest & Wildlife', 'Water Resources', 'Agriculture', 'Minerals & Energy',
                    'Manufacturing Industries', 'Lifelines of National Economy', 'Power Sharing', 'Federalism', 'Democracy & Diversity',
                    'Gender/Religion/Caste', 'Outcomes of Democracy', 'Development', 'Sectors of Economy', 'Money & Credit',
                    'Globalization', 'Consumer Rights'
                ]
            },
            english: {
                title: 'English',
                icon: 'fas fa-book',
                tasks: ['NCERT Reading', 'Grammar/Writing Practice', 'PYQs'],
                chapters: [
                    'A Letter to God', 'Nelson Mandela', 'Two Stories about Flying', 'From the Diary of Anne Frank', 'The Hundred Dresses',
                    'Glimpses of India', 'Mijbil the Otter', 'Madam Rides the Bus', 'The Sermon at Benares', 'The Proposal',
                    'Poems: Dust of Snow, Fire and Ice, etc.', 'Footprints: The Midnight Visitor, etc.'
                ]
            },
            hindi: {
                title: 'Hindi',
                icon: 'fas fa-font',
                tasks: ['NCERT Reading', 'व्याकरण (Grammar)', 'PYQs'],
                chapters: [
                    'सूरदास', 'तुलसीदास', 'जायसी', 'रैदास', 'मीराबाई', 'कबीर', 'किसान', 'माता का आँचल',
                    'लखनवी अंदाज', 'अतिथि', 'दीवान चमन लाल', 'पहली बार', 'साना साना हाथ जोड़ि',
                    'गीत अगीत', 'बिहारी', 'कक्षा भूल गए', 'मेरा बचpan', 'ल्हासा की ओर'
                ]
            }
        };

        let currentSubject = 'maths';
        let progressData = JSON.parse(localStorage.getItem('class10-progress')) || {};

        function toggleSidebar() {
            document.getElementById('sidebar').classList.toggle('open');
        }

        function getKey(subject, chapter, task) {
            return `${subject}_${chapter.replace(/[^a-zA-Z0-9]/g, '')}_${task.replace(/[^a-zA-Z0-9]/g, '')}`;
        }

        function formatTime(hours, minutes) {
            return `${hours}h ${minutes}m`;
        }

        function calculateTotalTime(subject) {
            const data = subjects[subject];
            let totalHours = 0, totalMinutes = 0;
            data.chapters.forEach(chapter => {
                data.tasks.forEach(task => {
                    const key = getKey(subject, chapter, task);
                    const saved = progressData[key] || { hours: 0, minutes: 0 };
                    totalHours += saved.hours || 0;
                    totalMinutes += saved.minutes || 0;
                });
            });
            totalHours += Math.floor(totalMinutes / 60);
            totalMinutes = totalMinutes % 60;
            return { hours: totalHours, minutes: totalMinutes };
        }

        function initSubject(subject) {
            try {
                const data = subjects[subject];
                if (!data) return console.error('Subject not found:', subject);
                
                document.getElementById('subject-title').textContent = `${data.title} Preparation Tracker`;

                // Update sidebar active
                document.querySelectorAll('.sidebar li').forEach(li => li.classList.remove('active'));
                const activeLi = Array.from(document.querySelectorAll('.sidebar li')).find(li => li.onclick.toString().includes(subject));
                if (activeLi) activeLi.classList.add('active');

                // Task Header
                const taskHeader = document.getElementById('task-header');
                taskHeader.innerHTML = '<div class="chapter-header">Chapters</div>';
                data.tasks.forEach(task => {
                    const div = document.createElement('div');
                    div.className = 'chapter-header';
                    div.innerHTML = `<i class="fas fa-tasks"></i> ${task}`;
                    taskHeader.appendChild(div);
                });

                // Chapter Grid
                const grid = document.getElementById('chapter-grid');
                grid.innerHTML = '';
                data.chapters.forEach(chapter => {
                    const chapterCell = document.createElement('div');
                    chapterCell.className = 'chapter-header';
                    chapterCell.innerHTML = `<i class="fas fa-bookmark"></i> ${chapter}`;
                    grid.appendChild(chapterCell);

                    data.tasks.forEach(task => {
                        const cell = document.createElement('div');
                        cell.className = 'task-cell';
                        const key = getKey(subject, chapter, task);
                        const saved = progressData[key] || { completed: false, hours: 0, minutes: 0 };

                        const checkbox = document.createElement('input');
                        checkbox.type = 'checkbox';
                        checkbox.checked = saved.completed;
                        checkbox.onchange = () => {
                            progressData[key] = { ...saved, completed: checkbox.checked };
                            localStorage.setItem('class10-progress', JSON.stringify(progressData));
                            updateSubjectProgress(subject);
                            updateOverallProgress();
                        };

                        const hoursLabel = document.createElement('label');
                        hoursLabel.textContent = 'Hrs';
                        const hoursInput = document.createElement('input');
                        hoursInput.type = 'number';
                        hoursInput.min = 0;
                        hoursInput.max = 24;
                        hoursInput.value = saved.hours || 0;
                        hoursInput.onchange = () => {
                            const newHours = parseInt(hoursInput.value) || 0;
                            progressData[key] = { ...saved, hours: newHours };
                            localStorage.setItem('class10-progress', JSON.stringify(progressData));
                            updateTimeDisplay(cell, newHours, saved.minutes || 0);
                            updateSubjectProgress(subject);
                        };

                        const minutesLabel = document.createElement('label');
                        minutesLabel.textContent = 'Min';
                        const minutesInput
