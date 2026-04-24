# Experiment 3: Form Handling and Validation

<div align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
</div>

## Project Overview

This repository contains the codebase for **Form Handling and Validation**, implemented as part of the College Experiment of Full Stack 2 curriculum. The objective of this experiment is to build controlled components and implement robust client-side validation logic for user input.

## Architecture & Data Flow

```mermaid
flowchart TD
    A[User Input] --> B[Controlled React State]
    B --> C{Validation Logic}
    C -->|Valid| D[Submit Form Data]
    C -->|Invalid| E[Set Error State]
    E --> F[Display Error Messages]
```

## Core Components

| Component | Responsibility | Technologies Used |
|-----------|----------------|-------------------|
| `App.tsx` | Form rendering, state handlers, and validation engine | React Hooks |
| `App.css` | Styling for valid/invalid input fields and success states | CSS |

## Key Features

- **Controlled Inputs**: Real-time synchronization of input fields with component state.
- **Comprehensive Validation**: Checking string lengths, patterns, and password matching.
- **Immediate Feedback**: Highlighting erroneous fields directly in the user interface.
- **Success Handling**: Conditional rendering upon successful submission.

## Getting Started

### Prerequisites
- Node.js (v16 or higher)

### Installation
```bash
npm install
npm run dev
```


## Source Code (`App.tsx`)

```tsx
import { useState } from 'react';
import './App.css';

function App() {
  const [formData, setFormData] = useState({
    username: '',
    email: '',
    password: '',
    confirmPassword: ''
  });

  const [errors, setErrors] = useState<Record<string, string>>({});
  const [submitted, setSubmitted] = useState(false);

  const validate = () => {
    const newErrors: Record<string, string> = {};
    if (!formData.username) newErrors.username = 'Username is required';
    if (!formData.email.includes('@')) newErrors.email = 'Invalid email address';
    if (formData.password.length < 6) newErrors.password = 'Password must be at least 6 characters';
    if (formData.password !== formData.confirmPassword) newErrors.confirmPassword = 'Passwords do not match';
    
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (validate()) {
      setSubmitted(true);
      console.log('Form Submitted:', formData);
    }
  };

  return (
    <div className="form-lab">
      <div className="form-card">
        <h1>Experiment 6: Form Handling</h1>
        <p>Implementation of controlled components and client-side validation.</p>

        {submitted ? (
          <div className="success-msg">
            <h2>Success!</h2>
            <p>Your account has been created successfully.</p>
            <button onClick={() => setSubmitted(false)}>Reset Form</button>
          </div>
        ) : (
          <form onSubmit={handleSubmit} className="signup-form">
            <div className="input-field">
              <label>Username</label>
              <input 
                type="text" 
                value={formData.username}
                onChange={(e) => setFormData({...formData, username: e.target.value})}
                className={errors.username ? 'error-input' : ''}
              />
              {errors.username && <span className="error-text">{errors.username}</span>}
            </div>

            <div className="input-field">
              <label>Email</label>
              <input 
                type="email" 
                value={formData.email}
                onChange={(e) => setFormData({...formData, email: e.target.value})}
                className={errors.email ? 'error-input' : ''}
              />
              {errors.email && <span className="error-text">{errors.email}</span>}
            </div>

            <div className="input-field">
              <label>Password</label>
              <input 
                type="password" 
                value={formData.password}
                onChange={(e) => setFormData({...formData, password: e.target.value})}
                className={errors.password ? 'error-input' : ''}
              />
              {errors.password && <span className="error-text">{errors.password}</span>}
            </div>

            <div className="input-field">
              <label>Confirm Password</label>
              <input 
                type="password" 
                value={formData.confirmPassword}
                onChange={(e) => setFormData({...formData, confirmPassword: e.target.value})}
                className={errors.confirmPassword ? 'error-input' : ''}
              />
              {errors.confirmPassword && <span className="error-text">{errors.confirmPassword}</span>}
            </div>

            <button type="submit" className="submit-btn">Create Account</button>
          </form>
        )}
      </div>
    </div>
  );
}

export default App;

```
