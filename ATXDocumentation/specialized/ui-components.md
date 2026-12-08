# UI Components

[← README](../README.md) · [components](../architecture/components.md#frontend-spa) · [structural — frontend graph](../diagrams/structural.md#5-frontend-module-graph) · [behavioral](../diagrams/behavioral.md)

## Table of Contents
- [Stack](#stack)
- [Routing](#routing)
- [Pages by Role](#pages-by-role)
- [Shared Components](#shared-components)
- [State & Context](#state--context)
- [API Access Pattern](#api-access-pattern)
- [Styling](#styling)
- [Orphaned Modules](#orphaned-modules)
- [UI Debt](#ui-debt)

## Stack
React 18.3 (StrictMode) · Vite 5 · MUI 5 + Emotion · Tailwind 3 (utility classes) · React Router 6 (`BrowserRouter`) · Amplify v6 Auth · react-toastify · material-react-table · recharts · react-markdown + react-syntax-highlighter · ldrs loaders.

## Routing
Top-level (`App.jsx:95-123`):

| Path | Element | Notes |
|------|---------|-------|
| `/` | `Navigate → /home` if signed in, else `Login` | |
| `/home/*` | `getHomePage()` → `AdminHomepage` (admin/techadmin) · `InstructorHomepage` or `StudentHomepage` (instructor, toggled by `isInstructorAsStudent`) · `StudentHomepage` (student) · `Login` | Group from access-token payload |
| `/student_course/*` | `CourseView` | Requires `course` state from parent |
| `/student_chat/*` | `StudentChat` | Requires `course` + `module` state |
| `/course/*` | `InstructorHomepage` | Nested routes below |

Nested in `InstructorHomepage.jsx:402-521`: `/` (course table), `:courseName/*` (course dashboard), `:courseName/edit-module/:moduleId`, `:courseName/edit-concept/:conceptId`, `:courseName/new-module`, `:courseName/new-concept`, `:courseName/student/:studentId`.

Amplify rewrite rule (`amplify-stack.ts`) serves `index.html` for non-asset paths (SPA deep links).

## Pages by Role

### Public
| Component | File | Responsibilities |
|-----------|------|------------------|
| `Login` | `pages/Login.jsx` (946 lines) | Sign-in, sign-up (+ `POST /student/create_user`), confirmation code, forgot/reset password, new-password challenge; client-side JWT verification |

### Student
| Component | File | APIs |
|-----------|------|------|
| `StudentHomepage` | `pages/student/StudentHomepage.jsx` | `GET /student/course`, `POST /student/enroll_student`, `GET /instructor/student_course` (instructor-as-student) |
| `CourseView` | `pages/student/CourseView.jsx` | `GET /student/course_page`; colour by score (`calculateColor`), groups modules by concept |
| `StudentChat` | `pages/student/StudentChat.jsx` (746 lines) | `GET /student/module`, `POST create_session`, `DELETE delete_session`, `GET get_messages`, `POST create_message`, `POST text_generation`, `PUT update_session_name`, `POST update_module_score`, `POST create_ai_message`, `DELETE delete_last_message` |

### Instructor
| Component | File | APIs |
|-----------|------|------|
| `InstructorHomepage` | `pages/instructor/InstructorHomepage.jsx` | `GET /instructor/courses`, `GET check_notifications_status`, `DELETE remove_completed_notification`; AppSync WebSocket |
| inner `CourseDetails` | same file :186 | Switches on `selectedComponent` (Analytics, EditCourse/Modules, Concepts, Prompt, Students, ChatLogs) |
| `InstructorSidebar` | `InstructorSidebar.jsx` | Navigation; notification badge for ChatLogs |
| `InstructorAnalytics` | `InstructorAnalytics.jsx` | `GET /instructor/analytics` → recharts |
| `InstructorConcepts` | `InstructorConcepts.jsx` | `GET view_concepts`, `PUT edit_concept` (material-react-table) |
| `InstructorEditConcept` / `InstructorNewConcept` | | `PUT edit_concept`, `DELETE delete_concept`, `GET view_modules` / `POST create_concept` |
| `InstructorModules` | `InstructorModules.jsx` | `GET view_modules`, `PUT reorder_module` |
| `InstructorNewModule` | `InstructorNewModule.jsx` | `GET view_concepts`, `POST create_module`, `GET generate_presigned_url` + S3 PUT |
| `InstructorEditCourse` | `InstructorEditCourse.jsx` (597 lines) | `GET get_all_files`, `PUT edit_module`, `PUT update_metadata`, `DELETE delete_file`, `DELETE delete_module` (+ `delete_module_s3`), presign |
| `PromptSettings` | `PromptSettings.jsx` | `GET get_prompt`, `PUT prompt`, `GET previous_prompts` |
| `ViewStudents` | `ViewStudents.jsx` | `GET view_students`, `GET get_access_code`, `PUT generate_access_code` |
| `StudentDetails` | `StudentDetails.jsx` | `GET student_modules_messages`, `DELETE delete_student` |
| `ChatLogs` | `ChatLogs.jsx` | `POST course_messages`, `GET fetch_chatlogs`, `GET check_notifications_status` |

### Admin
| Component | File | APIs |
|-----------|------|------|
| `AdminHomepage` | `pages/admin/AdminHomepage.jsx` | Switch: `AdminInstructors`, `AdminCourses`, `AdminCreateCourse`; detail views |
| `AdminSidebar` | `AdminSidebar.jsx` | Navigation |
| `AdminInstructors` | `AdminInstructors.jsx` | `GET /admin/instructors`, `POST elevate_instructor` |
| `AdminCourses` | `AdminCourses.jsx` | `GET /admin/courses` |
| `AdminCreateCourse` | `AdminCreateCourse.jsx` | `GET instructors`, `POST create_course`, `POST enroll_instructor`; client-side access-code generation |
| `CourseDetails` (admin) | `pages/admin/CourseDetails.jsx` | `GET courseInstructors`, `GET instructors`, `POST enroll_instructor`, `DELETE delete_course_instructor_enrolments`, `POST updateCourseAccess`, `DELETE delete_course` |
| `InstructorDetails` | `InstructorDetails.jsx` | `GET courses`, `GET instructorCourses`, `POST enroll_instructor`, `DELETE delete_instructor_enrolments`, `POST lower_instructor` |

## Shared Components

| Component | Props | Purpose |
|-----------|-------|---------|
| `AIMessage` | `{ message }` | Renders LLM output via `react-markdown`; code blocks via `react-syntax-highlighter` (`MarkdownRender`) |
| `StudentMessage` | `{ message, isMostRecent, onDelete, hasAiMessageAfter }` | Student bubble with delete-last action |
| `Session` | session item props (name, select, delete, rename) | Session list entry with inline rename |
| `FileManagement` | files, setters, delete handlers, metadata | Drag/drop upload list with per-file metadata |
| `StudentHeader` / `InstructorHeader` / `AdminHeader` | — | Top bars; `StudentHeader` calls `GET /student/get_name`; sign-out |
| `PageContainer` | `{ children }` | Full-height flex wrapper |
| `TypingIndicator` | — | Inline in `StudentChat` |

## State & Context
- Local `useState` per page; no global store.
- `UserContext` (instructor-as-student toggle) and `NotificationContext` (per-course chat-log badge).
- Course/module selection passed down from `App` as props (`setCourse`, `setModule`) — refreshing `/student_chat` loses state (pages rely on `sessionStorage`/props; deep-linking is fragile).

## API Access Pattern
```js
const session = await fetchAuthSession();
const token = session.tokens.idToken;
const { email } = await fetchUserAttributes();
const res = await fetch(`${import.meta.env.VITE_API_ENDPOINT}instructor/analytics?course_id=${encodeURIComponent(id)}`,
  { method: "GET", headers: { Authorization: token, "Content-Type": "application/json" } });
```
Repeated in every page; errors surfaced via `react-toastify`.

## Styling
- MUI theme in `Theme.jsx`; Tailwind via `index.css` (`@tailwind base/components/utilities`) and `tailwind.config.js` (content `./src/**/*.{js,jsx}`).
- `components.json` suggests an aborted shadcn/ui setup (no shadcn components present).

## Orphaned Modules

| File | Status |
|------|--------|
| `functions/useAuth.js`, `functions/handleAuth.js` | Not imported; depend on `aws-sdk` v2 |
| `functions/getSignedRequest.js`, `functions/sigV4Client.js` | Not imported; depend on `crypto-js` |
| `pages/instructor/CourseDetails.jsx` | Not imported (superseded by the inner `CourseDetails` in `InstructorHomepage.jsx`) |

## UI Debt
- Very large components (Login, StudentChat, InstructorEditCourse).
- 20 duplicated `titleCase`/`courseTitleCase` helpers.
- Browser-side orchestration of multi-step workflows (chat turn; module deletion across RDS + S3).
- `alert()` used for chat-log ready notification.
- `VITE_API_KEY` referenced but undefined.
- No tests, no TypeScript, no error boundary.
- Major upgrades pending: React 19, MUI 7, React Router 7, Tailwind 4, ESLint 9.
