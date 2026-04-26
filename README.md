# Full-stack-project
Project Overview
The project titled "Online Internship and Job Portal for Students" is designed to bridge the gap between students seeking internships and job opportunities and the recruiters looking for skilled talent. The platform provides a dedicated, student-focused space where users can discover, filter, and apply for opportunities that match their academic background, skills, and career aspirations.
The system addresses key limitations of existing platforms by offering advanced skill-based filters, real-time job listings, a personalized recommendation engine, resume upload and management, and a streamlined application tracking dashboard. Recruiters are provided with a separate panel to post opportunities, manage applicants, and shortlist candidates efficiently.
Built with a React.js frontend, Node.js/Express.js backend, and MongoDB database, the portal ensures a responsive, intuitive, and scalable experience for both students and recruiters — making the transition from campus to career smoother and more transparent.

Module-Wise Breakdown
User Authentication Module
Handles secure registration and login for two distinct user types — Students and Recruiters. Implements JWT-based session management, bcrypt password hashing, and role-based access control to ensure each user type only accesses their permitted features.

Student Profile Module
Allows students to build and maintain their academic and professional profiles including:
•	Personal details, degree, branch, and graduation year
•	Skills, certifications, and project descriptions
•	Resume upload and version management (PDF support)
•	Portfolio links (GitHub, LinkedIn, personal website)

Job and Internship Listing Module
Enables recruiters to post detailed opportunities with fields including role title, company name, location (remote or on-site), stipend or CTC, duration, required skills, and application deadline. All listings are stored in MongoDB and indexed for fast retrieval.

Smart Search and Filter Module
Provides students with powerful search and filtering options:
•	Filter by role type (internship / full-time / part-time)
•	Filter by location, stipend range, duration, and industry
•	Keyword search across titles, companies, and skill tags
•	Sort by newest, deadline, or relevance score

Personalized Recommendation Engine Module
Analyzes each student's profile — including skills, past applications, and saved jobs — to generate personalized job recommendations. Uses a skill-matching algorithm to rank listings by compatibility score and displays tailored suggestions on the student dashboard.

Application Management Module
Students can apply directly through the portal. The module manages:
•	One-click application submission with cover letter option
•	Application status tracking (Applied, Shortlisted, Rejected, Offered)
•	Deadline reminders and application history
•	Withdrawal of applications before review

Recruiter Dashboard Module
Provides recruiters with a full management interface to post and edit listings, view and filter applicants, download resumes, update application statuses, and communicate with shortlisted candidates through the platform's messaging system.

Notification and Alert Module
Sends real-time in-app notifications and optional email alerts for:
•	New job matches based on student profile
•	Application status updates from recruiters
•	Upcoming application deadlines
•	New messages from recruiter or support

Functionalities
The Online Internship and Job Portal for Students provides the following functionalities:

Dual-Role Registration and Login
The portal supports two distinct user roles: Student and Recruiter. Each role has a separate registration flow capturing relevant details. Login is secured via JWT tokens with a configurable expiry, and passwords are hashed using bcrypt with 12 salt rounds. A forgot-password flow with email OTP is also supported.

Student Profile Builder
Students can create rich profiles with:
•	Academic details: university, degree, branch, CGPA, graduation year
•	Technical and soft skills with proficiency tags
•	Work experience, projects, and certifications
•	Profile picture and resume (PDF upload, max 5 MB)
•	Public portfolio links for external verification

Job and Internship Discovery
A searchable, filterable listing page shows all active opportunities. Students can apply smart filters (role type, location, stipend, skills, duration) and sort results by newest, deadline, or match score. Each listing card shows key details with a quick-apply button.

Personalized Job Recommendations
Based on the student's skill set and application history, the recommendation engine ranks all available listings by a compatibility score and displays the top 10 matches on the dashboard. Recommendations update automatically whenever the student updates their profile or skills.

Seamless Application Submission
Students can apply to any listing with a single click. The application form allows:
•	Auto-fill from profile data
•	Custom cover letter input (optional, max 500 words)
•	Resume selection from uploaded versions
•	Confirmation notification upon successful submission

Application Tracking Dashboard
A dedicated My Applications section shows all submitted applications with real-time status indicators: Applied, Under Review, Shortlisted, Rejected, and Offer Received. Students can view recruiter feedback and timeline for each application.

Resume Upload and Management
Students can upload multiple resume versions (PDF) and label them by purpose (e.g., 'Software Internship Resume', 'Data Science Resume'). The portal stores resumes securely and allows quick selection during application. Resume metadata is displayed with file name, upload date, and size.

Recruiter Job Posting
Recruiters can post listings with the following fields:
•	Role title, company name, industry, and company logo
•	Location type (remote / on-site / hybrid) and city
•	Duration (for internships) or employment type (full-time / part-time)
•	Stipend / CTC range, required skills, and eligibility criteria
•	Application deadline and auto-close on deadline

Applicant Management for Recruiters
The recruiter dashboard displays all applications per listing with filtering by status. Recruiters can:
•	View full student profiles and download resumes
•	Move applicants through stages (Shortlist, Reject, Offer)
•	Add private notes per applicant
•	Send bulk status-update notifications to applicants

Save and Bookmark Listings
Students can bookmark listings they are interested in but not yet ready to apply for. Bookmarked listings are accessible in the Saved Jobs section with deadline countdown timers to prevent missed applications.

Real-Time Notifications
In-app notifications alert users to key events without requiring a page refresh:
•	Students: new recommendations, application status changes, deadline alerts
•	Recruiters: new applications received, profile updates from shortlisted candidates

Responsive Interface with Dark / Light Mode
The portal is fully responsive across desktop, tablet, and mobile devices. Users can toggle between dark mode and light mode, with the preference saved to their account for persistence across sessions.

Technology Used
Programming Languages: JavaScript (ES2022+), HTML5, CSS3

Frontend:
React.js (component-based UI with hooks and context API for state management)
Tailwind CSS (utility-first responsive styling and dark mode support)
React Router v6 (client-side routing for SPA navigation)
Axios (HTTP client for REST API communication)
Lucide React (icon library for consistent UI iconography)

Backend:
Node.js with Express.js (RESTful API server and middleware pipeline)
Mongoose (ODM for MongoDB schema definition and data validation)
jsonwebtoken (JWT generation and verification for session management)
bcryptjs (password hashing with configurable salt rounds)
Multer (multipart form-data handling for resume and image uploads)
Nodemailer (email notifications for OTP and status updates)

Database:
MongoDB Atlas (cloud-hosted NoSQL database for flexible document storage)

Other Tools:
Git and GitHub (version control, branch management, and collaboration)
Visual Studio Code (primary code editor)
Postman (REST API testing and documentation)
Node.js and npm (dependency management and script execution)



Conclusion and Future Scope
Conclusion
The Online Internship and Job Portal for Students successfully delivers a comprehensive, student-centered platform that simplifies the process of discovering and applying for internships and job opportunities. The system integrates role-based authentication, smart search and filters, a personalized recommendation engine, resume management, and a real-time application tracking dashboard — all within a responsive and intuitive interface.
The recruiter dashboard provides a streamlined workflow for posting listings and managing applicants, while the student dashboard gives clear visibility into application statuses and personalized job matches. Together, these features make the transition from campus to career significantly more efficient and transparent.
Overall, the project demonstrates a practical full-stack implementation that addresses real challenges faced by students and recruiters, and serves as a strong educational reference for building scalable, role-based web applications using modern JavaScript technologies.

Future Scope
The project can be further enhanced with the following improvements:
•	Integration of an AI-powered cover letter generator using the Anthropic or OpenAI API
•	Addition of a video introduction feature allowing students to attach a short profile video
•	Implementation of in-portal messaging and interview scheduling between students and recruiters
•	Development of a campus placement cell admin panel for university career services teams
•	Integration with LinkedIn and GitHub OAuth for faster profile import and verification
•	Addition of a skill assessment module with coding challenges linked to job requirements
•	Mobile application for iOS and Android using React Native with push notifications
•	Analytics dashboard for recruiters showing applicant demographics and conversion metrics



Appendix
AI-Generated Project Elaboration / Breakdown Report
The project "Online Internship and Job Portal for Students" is a full-stack web application that addresses the real-world challenge students face when searching for internships and job opportunities that match their skills and aspirations. The platform provides a student-first experience with a personalized recommendation engine, intuitive filters, real-time status tracking, and seamless resume management — all in one place.
•	The authentication system uses JWT-based sessions with role-based access control to deliver distinct experiences for Students and Recruiters. bcrypt password hashing ensures that user credentials are stored securely, and a forgot-password flow with email OTP adds an additional layer of account recovery security.
•	A core differentiator of the platform is its skill-matching recommendation engine, which analyzes the student's profile and generates a ranked list of opportunities by compatibility score. This ensures that students see the most relevant listings first, reducing the time spent on manual searching.
•	The portal is developed using React.js for the frontend and Node.js/Express.js for the backend API, with MongoDB Atlas serving as the cloud-hosted database. Resume files are handled securely using Multer middleware with file-type validation and size limits. The responsive UI is styled using Tailwind CSS with full dark mode support.
•	The recruiter-side features — including listing management, applicant review, status updates, and private notes — make the portal a complete end-to-end hiring solution. GitHub is used for version control and the codebase is organized into clearly separated frontend and backend directories with documented API endpoints.

Overall, this project serves as a comprehensive, production-ready reference implementation for building role-based, full-stack web applications that solve a genuine and widespread student career development challenge.

Problem Statement
Students face challenges finding internships and job opportunities that align with their skills and aspirations. Existing platforms often lack effective filters, intuitive interfaces, and real-time updates. A dedicated portal is required to bridge the gap between students and recruiters, offering seamless applications, resume submissions, and personalized job recommendations.

Solution / Code

authMiddleware.js
import jwt from 'jsonwebtoken';

const JWT_SECRET = process.env.JWT_SECRET || 'portal-dev-secret';

export function generateToken(userId, role) {
  return jwt.sign({ userId, role }, JWT_SECRET, { expiresIn: '24h' });
}

export function verifyToken(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer '))
    return res.status(401).json({ error: 'No token provided' });
  try {
    const token = authHeader.split(' ')[1];
    req.user = jwt.verify(token, JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid or expired token' });
  }
}

export function requireRole(...roles) {
  return (req, res, next) => {
    if (!roles.includes(req.user?.role))
      return res.status(403).json({ error: 'Access denied: insufficient role' });
    next();
  };
}

models/User.js
import mongoose from 'mongoose';
import bcrypt from 'bcryptjs';

const userSchema = new mongoose.Schema({
  name:       { type: String, required: true, trim: true },
  email:      { type: String, required: true, unique: true, lowercase: true },
  password:   { type: String, required: true },
  role:       { type: String, enum: ['student', 'recruiter'], required: true },
  // Student-specific fields
  university: String,
  degree:     String,
  branch:     String,
  cgpa:       Number,
  gradYear:   Number,
  skills:     [String],
  resumeUrl:  String,
  portfolio:  { github: String, linkedin: String, website: String },
  // Recruiter-specific fields
  company:    String,
  designation: String,
  savedJobs:  [{ type: mongoose.Schema.Types.ObjectId, ref: 'Job' }],
}, { timestamps: true });

userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 12);
  next();
});

userSchema.methods.comparePassword = function (plain) {
  return bcrypt.compare(plain, this.password);
};

export default mongoose.model('User', userSchema);

models/Job.js
import mongoose from 'mongoose';

const jobSchema = new mongoose.Schema({
  title:        { type: String, required: true },
  company:      { type: String, required: true },
  recruiter:    { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  type:         { type: String, enum: ['internship','full-time','part-time'], required: true },
  location:     { type: String, required: true },
  locationType: { type: String, enum: ['remote','on-site','hybrid'] },
  stipend:      { min: Number, max: Number },
  duration:     String,
  skills:       [String],
  description:  String,
  eligibility:  String,
  deadline:     Date,
  isActive:     { type: Boolean, default: true },
  applicants:   [{
    student:     { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    status:      { type: String, enum: ['applied','reviewing','shortlisted',
                  'rejected','offered'], default: 'applied' },
    coverLetter: String,
    resumeUrl:   String,
    appliedAt:   { type: Date, default: Date.now },
    note:        String,
  }],
}, { timestamps: true });

jobSchema.index({ title: 'text', company: 'text', skills: 'text' });

export default mongoose.model('Job', jobSchema);

routes/jobRoutes.js
import express from 'express';
import Job from '../models/Job.js';
import { verifyToken, requireRole } from '../authMiddleware.js';

const router = express.Router();

// Get all active jobs with filters
router.get('/', async (req, res) => {
  try {
    const { type, location, skills, search, sort } = req.query;
    const query = { isActive: true };
    if (type)     query.type = type;
    if (location) query.location = new RegExp(location, 'i');
    if (skills)   query.skills = { $in: skills.split(',') };
    if (search)   query.$text = { $search: search };
    const sortOpts = sort === 'deadline' ? { deadline: 1 } : { createdAt: -1 };
    const jobs = await Job.find(query).sort(sortOpts).limit(50);
    res.json(jobs);
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// Post a new job (recruiter only)
router.post('/', verifyToken, requireRole('recruiter'), async (req, res) => {
  try {
    const job = await Job.create({ ...req.body, recruiter: req.user.userId });
    res.status(201).json(job);
  } catch (err) { res.status(400).json({ error: err.message }); }
});

// Apply to a job (student only)
router.post('/:id/apply', verifyToken, requireRole('student'), async (req, res) => {
  try {
    const job = await Job.findById(req.params.id);
    if (!job || !job.isActive)
      return res.status(404).json({ error: 'Job not found or closed' });
    const alreadyApplied = job.applicants.some(
      a => a.student.toString() === req.user.userId
    );
    if (alreadyApplied)
      return res.status(400).json({ error: 'Already applied to this job' });
    job.applicants.push({
      student: req.user.userId,
      coverLetter: req.body.coverLetter,
      resumeUrl: req.body.resumeUrl,
    });
    await job.save();
    res.json({ message: 'Application submitted successfully' });
  } catch (err) { res.status(500).json({ error: err.message }); }
});

// Update applicant status (recruiter only)
router.patch('/:id/applicants/:appId', verifyToken, requireRole('recruiter'),
  async (req, res) => {
    try {
      const job = await Job.findById(req.params.id);
      const app = job.applicants.id(req.params.appId);
      if (!app) return res.status(404).json({ error: 'Applicant not found' });
      app.status = req.body.status;
      if (req.body.note) app.note = req.body.note;
      await job.save();
      res.json({ message: 'Status updated', app });
    } catch (err) { res.status(500).json({ error: err.message }); }
  }
);

export default router;

recommendationEngine.js
/**
 * Scores each job listing against a student's skill set.
 * Returns the top N jobs sorted by descending compatibility score.
 */
export function getRecommendations(studentSkills = [], jobs = [], topN = 10) {
  if (!studentSkills.length) return jobs.slice(0, topN);

  const normalized = studentSkills.map(s => s.toLowerCase().trim());

  const scored = jobs.map(job => {
    const jobSkills = (job.skills || []).map(s => s.toLowerCase().trim());
    const matched   = jobSkills.filter(s => normalized.includes(s));
    const score     = jobSkills.length > 0
      ? (matched.length / jobSkills.length) * 100
      : 0;
    return { ...job, matchScore: Math.round(score) };
  });

  return scored
    .filter(j => j.matchScore > 0)
    .sort((a, b) => b.matchScore - a.matchScore)
    .slice(0, topN);
}

export function getMatchBadge(score) {
  if (score >= 80) return { label: 'Excellent Match', color: 'green'  };
  if (score >= 50) return { label: 'Good Match',      color: 'blue'   };
  if (score >= 25) return { label: 'Partial Match',   color: 'yellow' };
  return              { label: 'Low Match',        color: 'gray'   };
}

components/JobCard.jsx
import React from 'react';
import { MapPin, Clock, Banknote, Bookmark, BookmarkCheck } from 'lucide-react';
import { getMatchBadge } from '../utils/recommendationEngine.js';

const JobCard = ({ job, onApply, onSave, isSaved, isApplied }) => {
  const badge = job.matchScore != null ? getMatchBadge(job.matchScore) : null;

  return (
    <div className='bg-white dark:bg-gray-800 rounded-xl shadow-sm border
      border-gray-200 dark:border-gray-700 p-5 hover:shadow-md transition-shadow'>

      <div className='flex justify-between items-start mb-3'>
        <div>
          <h3 className='text-lg font-bold text-gray-900 dark:text-white'>{job.title}</h3>
          <p className='text-blue-600 font-medium'>{job.company}</p>
        </div>
        <button onClick={() => onSave(job._id)}
          className='text-gray-400 hover:text-blue-600 transition-colors'>
          {isSaved
            ? <BookmarkCheck className='w-5 h-5 text-blue-600'/>
            : <Bookmark className='w-5 h-5'/>}
        </button>
      </div>

      <div className='flex flex-wrap gap-2 mb-3'>
        <span className='flex items-center text-sm text-gray-500'>
          <MapPin className='w-4 h-4 mr-1'/>{job.location}
        </span>
        <span className='flex items-center text-sm text-gray-500'>
          <Clock className='w-4 h-4 mr-1'/>{job.duration || job.type}
        </span>
        {job.stipend?.min && (
          <span className='flex items-center text-sm text-green-600'>
            <Banknote className='w-4 h-4 mr-1'/>
            {job.stipend.min.toLocaleString()} – {job.stipend.max?.toLocaleString()} /mo
          </span>
        )}
      </div>

      <div className='flex flex-wrap gap-1 mb-4'>
        {(job.skills || []).slice(0,5).map(skill => (
          <span key={skill}
            className='px-2 py-1 text-xs bg-blue-50 text-blue-700 rounded-full'>
            {skill}
          </span>
        ))}
      </div>

      <div className='flex items-center justify-between'>
        {badge && (
          <span className={`text-xs font-semibold px-2 py-1 rounded-full
            bg-${badge.color}-100 text-${badge.color}-700`}>
            {job.matchScore}% {badge.label}
          </span>
        )}
        <button
          onClick={() => onApply(job._id)}
          disabled={isApplied}
          className={`px-4 py-2 rounded-lg text-sm font-medium transition-colors
            ${isApplied
              ? 'bg-gray-100 text-gray-400 cursor-not-allowed'
              : 'bg-blue-600 text-white hover:bg-blue-700'}`}>
          {isApplied ? 'Applied' : 'Apply Now'}
        </button>
      </div>
    </div>
  );
};

export default JobCard;

components/StudentDashboard.jsx
import React, { useState, useEffect } from 'react';
import { Briefcase, BookmarkIcon, CheckCircle, Clock } from 'lucide-react';
import JobCard              from './JobCard';
import { getRecommendations } from '../utils/recommendationEngine.js';
import axios                from 'axios';

const STATUS_COLORS = {
  applied:     'blue',
  reviewing:   'yellow',
  shortlisted: 'green',
  rejected:    'red',
  offered:     'purple',
};

const StudentDashboard = ({ user }) => {
  const [jobs,         setJobs]         = useState([]);
  const [applications, setApplications] = useState([]);
  const [activeTab,    setActiveTab]    = useState('recommended');

  useEffect(() => {
    axios.get('/api/jobs').then(r => setJobs(r.data));
    axios.get('/api/users/me/applications').then(r => setApplications(r.data));
  }, []);

  const recommended = getRecommendations(user.skills, jobs);
  const appliedIds   = new Set(applications.map(a => a.jobId));
  const savedIds     = new Set(user.savedJobs  || []);

  const handleApply = async (jobId) => {
    await axios.post(`/api/jobs/${jobId}/apply`, { resumeUrl: user.resumeUrl });
    setApplications(prev => [...prev, { jobId, status: 'applied' }]);
  };

  const handleSave = async (jobId) => {
    await axios.patch('/api/users/me/saved', { jobId });
  };

  return (
    <div className='max-w-5xl mx-auto px-4 py-8'>
      <h2 className='text-2xl font-bold mb-6 dark:text-white'>
        Welcome back, {user.name}
      </h2>

      {/* Stats Row */}
      <div className='grid grid-cols-4 gap-4 mb-8'>
        {[
          { icon: Briefcase,    label: 'Applications', value: applications.length,    color: 'blue'   },
          { icon: CheckCircle,  label: 'Shortlisted',  value: applications.filter(a=>a.status==='shortlisted').length, color: 'green' },
          { icon: Clock,        label: 'Pending',      value: applications.filter(a=>a.status==='applied').length,     color: 'amber' },
          { icon: BookmarkIcon, label: 'Saved',        value: savedIds.size,          color: 'purple' },
        ].map(({ icon: Icon, label, value, color }) => (
          <div key={label} className={`bg-${color}-50 border border-${color}-200
            rounded-xl p-4 flex items-center justify-between`}>
            <div>
              <p className={`text-xs text-${color}-600 font-medium`}>{label}</p>
              <p className={`text-2xl font-bold text-${color}-900`}>{value}</p>
            </div>
            <Icon className={`w-8 h-8 text-${color}-400`}/>
          </div>
        ))}
      </div>

      {/* Tabs */}
      <div className='flex space-x-4 border-b mb-6'>
        {['recommended','all','applications'].map(tab => (
          <button key={tab} onClick={() => setActiveTab(tab)}
            className={`pb-2 text-sm font-medium capitalize border-b-2 transition-colors
              ${activeTab===tab
                ? 'border-blue-600 text-blue-600'
                : 'border-transparent text-gray-500 hover:text-gray-700'}`}>
            {tab.replace('applications','My Applications')}
          </button>
        ))}
      </div>

      {/* Content */}
      {activeTab === 'recommended' && (
        <div className='grid gap-4'>
          {recommended.map(job => (
            <JobCard key={job._id} job={job}
              onApply={handleApply} onSave={handleSave}
              isApplied={appliedIds.has(job._id)}
              isSaved={savedIds.has(job._id)} />
          ))}
        </div>
      )}

      {activeTab === 'applications' && (
        <div className='space-y-3'>
          {applications.map((app, i) => (
            <div key={i}
              className='bg-white dark:bg-gray-800 rounded-xl border p-4
                flex items-center justify-between'>
              <div>
                <p className='font-semibold dark:text-white'>{app.jobTitle}</p>
                <p className='text-sm text-gray-500'>{app.company}</p>
              </div>
              <span className={`px-3 py-1 rounded-full text-xs font-medium
                bg-${STATUS_COLORS[app.status]}-100
                text-${STATUS_COLORS[app.status]}-700`}>
                {app.status.charAt(0).toUpperCase()+app.status.slice(1)}
              </span>
            </div>
          ))}
        </div>
      )}
    </div>
  );
};

export default StudentDashboard;

