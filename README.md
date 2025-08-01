# students_result_system
A Student Result Management System that allows teachers to input marks and students to view their results.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Result Management</title>
    <!-- Use the Inter font from Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Tailwind CSS CDN for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
        }
        /* Custom styling for input fields */
        .input-field {
            @apply w-full p-3 rounded-lg border-2 border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-all duration-200;
        }
        /* Custom styling for buttons */
        .btn {
            @apply px-6 py-3 rounded-lg font-semibold text-white transition-all duration-300 transform hover:scale-105;
        }
        .btn-blue {
            @apply bg-blue-600 hover:bg-blue-700;
        }
        .btn-gray {
            @apply bg-gray-500 hover:bg-gray-600;
        }
        /* Custom styling for the result card */
        .result-card {
            @apply bg-white p-8 rounded-xl shadow-lg;
        }
        /* Custom styling for dynamic subject inputs */
        .subject-input-group {
            @apply flex flex-col sm:flex-row space-y-2 sm:space-y-0 sm:space-x-4 mb-4;
        }
    </style>
</head>
<body class="p-4 sm:p-8">

    <div class="max-w-4xl mx-auto bg-white p-6 sm:p-12 rounded-xl shadow-2xl">
        <!-- Main Heading -->
        <h1 class="text-3xl sm:text-4xl font-bold text-center text-gray-800 mb-8">
            Student Result Management
        </h1>

        <!-- Student Information Form -->
        <div class="mb-8">
            <h2 class="text-xl sm:text-2xl font-semibold text-gray-700 mb-4">Student Details</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                    <label for="studentName" class="block text-gray-600 font-medium mb-2">Student Name</label>
                    <input type="text" id="studentName" placeholder="Enter student's name" class="input-field" required>
                </div>
                <div>
                    <label for="rollNumber" class="block text-gray-600 font-medium mb-2">Roll Number</label>
                    <input type="text" id="rollNumber" placeholder="Enter roll number" class="input-field" required>
                </div>
            </div>
        </div>

        <!-- Subject Marks Input Form -->
        <div class="mb-8">
            <h2 class="text-xl sm:text-2xl font-semibold text-gray-700 mb-4">Subject Marks</h2>
            <div id="subjectsContainer" class="space-y-4">
                <!-- Initial subject inputs -->
                <div class="subject-input-group">
                    <input type="text" placeholder="Subject Name" class="subject-name input-field sm:w-1/2" required>
                    <input type="number" placeholder="Marks Obtained (e.g., 85)" class="subject-marks input-field sm:w-1/4" min="0" max="100" required>
                    <input type="number" placeholder="Total Marks (e.g., 100)" class="subject-total input-field sm:w-1/4" value="100" min="0" required>
                </div>
            </div>
            <!-- Button to add more subjects -->
            <button id="addSubjectBtn" class="btn btn-gray mt-4">Add More Subjects</button>
        </div>

        <!-- Action Button -->
        <div class="flex justify-center mb-10">
            <button id="calculateBtn" class="btn btn-blue w-full sm:w-auto">Calculate Result</button>
        </div>

        <!-- Result Display Section (initially hidden) -->
        <div id="resultSection" class="hidden result-card mt-8">
            <h2 class="text-xl sm:text-2xl font-bold text-gray-800 mb-4">Final Result</h2>
            <div class="mb-6 border-b pb-4">
                <p class="text-lg text-gray-700"><span class="font-semibold">Student Name:</span> <span id="displayStudentName"></span></p>
                <p class="text-lg text-gray-700"><span class="font-semibold">Roll Number:</span> <span id="displayRollNumber"></span></p>
            </div>
            
            <!-- Result Table -->
            <div class="overflow-x-auto mb-6">
                <table class="min-w-full divide-y divide-gray-200 rounded-lg overflow-hidden">
                    <thead class="bg-gray-50">
                        <tr>
                            <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Subject</th>
                            <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Marks</th>
                            <th scope="col" class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total Marks</th>
                        </tr>
                    </thead>
                    <tbody id="resultTableBody" class="bg-white divide-y divide-gray-200">
                        <!-- Results will be injected here by JavaScript -->
                    </tbody>
                </table>
            </div>
            
            <!-- Summary -->
            <div class="text-center sm:text-right mt-6">
                <p class="text-xl sm:text-2xl font-bold text-gray-800 mb-2">Total Marks: <span id="totalMarks">0</span></p>
                <p class="text-xl sm:text-2xl font-bold text-blue-600">Percentage: <span id="percentage">0.00%</span></p>
            </div>
        </div>

        <!-- Error Message Display -->
        <div id="errorMessage" class="hidden bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded-lg mt-4" role="alert">
            <strong class="font-bold">Error!</strong>
            <span id="errorText" class="block sm:inline ml-2"></span>
        </div>
    </div>

    <script>
        // Get references to all the necessary HTML elements
        const studentNameInput = document.getElementById('studentName');
        const rollNumberInput = document.getElementById('rollNumber');
        const subjectsContainer = document.getElementById('subjectsContainer');
        const addSubjectBtn = document.getElementById('addSubjectBtn');
        const calculateBtn = document.getElementById('calculateBtn');
        const resultSection = document.getElementById('resultSection');
        const displayStudentName = document.getElementById('displayStudentName');
        const displayRollNumber = document.getElementById('displayRollNumber');
        const resultTableBody = document.getElementById('resultTableBody');
        const totalMarksDisplay = document.getElementById('totalMarks');
        const percentageDisplay = document.getElementById('percentage');
        const errorMessage = document.getElementById('errorMessage');
        const errorText = document.getElementById('errorText');

        // Function to create a new subject input group
        function createSubjectInput() {
            const subjectDiv = document.createElement('div');
            subjectDiv.className = 'subject-input-group';
            
            // HTML for the subject inputs and a remove button
            subjectDiv.innerHTML = `
                <input type="text" placeholder="Subject Name" class="subject-name input-field sm:w-1/2" required>
                <input type="number" placeholder="Marks Obtained (e.g., 85)" class="subject-marks input-field sm:w-1/4" min="0" max="100" required>
                <input type="number" placeholder="Total Marks (e.g., 100)" class="subject-total input-field sm:w-1/4" value="100" min="0" required>
                <button type="button" class="remove-subject-btn text-red-500 font-bold ml-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                </button>
            `;
            // Add event listener to the new remove button
            subjectDiv.querySelector('.remove-subject-btn').addEventListener('click', () => {
                subjectDiv.remove();
            });
            return subjectDiv;
        }

        // Event listener for the "Add More Subjects" button
        addSubjectBtn.addEventListener('click', () => {
            subjectsContainer.appendChild(createSubjectInput());
        });

        // Event listener for the "Calculate Result" button
        calculateBtn.addEventListener('click', () => {
            // Hide previous error message
            errorMessage.classList.add('hidden');
            
            // Get student details
            const studentName = studentNameInput.value.trim();
            const rollNumber = rollNumberInput.value.trim();

            // Validate student details
            if (!studentName || !rollNumber) {
                showError("Please enter the student's name and roll number.");
                return;
            }

            // Get all subject inputs
            const subjectNames = document.querySelectorAll('.subject-name');
            const subjectMarks = document.querySelectorAll('.subject-marks');
            const subjectTotals = document.querySelectorAll('.subject-total');
            
            let totalMarks = 0;
            let grandTotalMarks = 0;
            resultTableBody.innerHTML = ''; // Clear previous results

            // Iterate over all subjects to calculate total and populate table
            for (let i = 0; i < subjectNames.length; i++) {
                const name = subjectNames[i].value.trim();
                const marks = parseFloat(subjectMarks[i].value);
                const total = parseFloat(subjectTotals[i].value);
                
                // Validate subject details
                if (!name || isNaN(marks) || isNaN(total) || marks < 0 || total < 0 || marks > total) {
                    showError("Please check all subject inputs. Ensure marks are numbers and marks obtained are not greater than total marks.");
                    return;
                }
                
                totalMarks += marks;
                grandTotalMarks += total;

                // Create a new table row for the subject
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td class="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">${name}</td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${marks}</td>
                    <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${total}</td>
                `;
                resultTableBody.appendChild(row);
            }
            
            // Calculate percentage
            const percentage = grandTotalMarks > 0 ? ((totalMarks / grandTotalMarks) * 100).toFixed(2) : '0.00';
            
            // Update the result section with calculated data
            displayStudentName.textContent = studentName;
            displayRollNumber.textContent = rollNumber;
            totalMarksDisplay.textContent = totalMarks;
            percentageDisplay.textContent = `${percentage}%`;

            // Display the result section
            resultSection.classList.remove('hidden');
            
            // Scroll to the result section for better UX on smaller screens
            resultSection.scrollIntoView({ behavior: 'smooth' });
        });

        // Function to display an error message
        function showError(message) {
            errorText.textContent = message;
            errorMessage.classList.remove('hidden');
            // Scroll to the error message
            errorMessage.scrollIntoView({ behavior: 'smooth' });
        }
    </script>
