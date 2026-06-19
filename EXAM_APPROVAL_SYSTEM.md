# Exam Results Approval System

## Overview
VaoEdu now includes a comprehensive exam approval workflow to ensure data integrity and parent access control.

## Exam Status Workflow

### Status States

1. **Draft** (Default)
   - Initial state when exam is created
   - Teachers can enter grades
   - Admin can edit, delete, or approve
   - Results NOT visible to parents
   - Badge: Gray "Draft"

2. **Locked** (After Approval)
   - Set automatically after approval
   - Grades are finalized
   - No further editing allowed
   - Results visible to parents
   - Badge: Amber "Locked"

3. **Approved** (Final)
   - Indicates results have been approved by admin
   - Parents can now see results in their report card
   - Badge: Green "Approved"

## User Workflows

### School Admin Workflow

1. **Create Exam**
   - Navigate to Exams & Results
   - Click "Add Exam"
   - Enter exam name, date, class, subjects
   - Exam created in "Draft" status

2. **Monitor Grade Entry**
   - Teachers enter grades in Grades view
   - Exam remains editable
   - Parents cannot see results yet

3. **Review Results**
   - Click exam name to view all results
   - Check for errors or missing grades
   - Can still edit before approving

4. **Approve Results**
   - Click green checkmark (✓) button on exam
   - System automatically locks the exam
   - Results now visible to parents
   - Locked icon appears (cannot edit)

5. **Prevent Accidental Deletion**
   - Delete button disabled for locked exams
   - Alert shown if attempt made

### Teacher Workflow

1. **Enter Grades**
   - Go to Grades view
   - Select exam (draft status only)
   - Select subject
   - Enter marks for each student
   - Grades saved automatically
   - Can edit until approval

2. **After Approval**
   - Input fields become disabled
   - Message: "Results Locked - This exam has been approved"
   - Cannot make changes

### Parent Workflow

1. **Check Child's Results**
   - Parent portal shows "Approved" exams only
   - Report card displays:
     - Latest exam performance
     - Subject-wise marks and grades
     - Performance trend
     - Class rank
   - Cannot see draft/locked exams

2. **Waiting for Approval**
   - Exams in draft status are completely hidden
   - Parent sees no results until approved
   - Message explains: "Results will be visible after school approval"

## Data Protection Features

### Cannot Delete Approved Results
```
if (exam.status === "approved") {
  alert("Cannot delete approved exam results. Contact admin to unapprove first.")
  return
}
```

### Cannot Edit Locked Marks
- Grade input fields disabled when `exam.status = "approved"`
- Visual indicator: Disabled state styling
- Message: "Results Locked"

### Parent Visibility Filter
```javascript
const studentExams = data.exams
  .filter((e) => e.classId === student.classId && e.status === "approved")
```
Only approved exams appear in parent portal.

## Database Structure

### Exam Model Update
```typescript
interface Exam {
  id: string
  name: string
  date: string
  classId: string
  subjectIds: string[]
  status: "draft" | "locked" | "approved"  // NEW
  approvedBy?: string                       // NEW
  approvedAt?: string                       // NEW
}
```

### New Store Methods
- `approveExam(id, approvedBy)` - Approve and lock exam
- `lockExam(id)` - Lock exam (prevent editing)

## UI Changes

### Exams List (Admin View)
- Status badges on each exam
- Green checkmark button to approve (draft exams only)
- Lock icon for locked exams
- Edit/Delete buttons disabled for locked exams

### Grades View (Teacher View)
- Shows locked message for approved exams
- Input fields disabled
- Cannot select locked exams from dropdown

### Parent Portal
- Only shows approved exams
- Results display with subject marks, grades, trend
- Clear separation from pending results

## Security Notes

1. **Data Integrity**
   - Approved results cannot be modified
   - Teachers cannot override approval
   - Only admin can manage approval status

2. **Parent Access Control**
   - Parents only see approved results
   - Draft/locked exams hidden completely
   - No partial data leakage

3. **Audit Trail**
   - `approvedBy` field tracks who approved
   - `approvedAt` records approval date
   - Future: Could implement logs for compliance

## Future Enhancements

- [ ] Unapprove functionality for corrections
- [ ] Batch approve multiple exams
- [ ] Email notification to parents on approval
- [ ] Audit log of all approvals
- [ ] Export approved results report
- [ ] Approval signature/verification
- [ ] Comment system for feedback before approval

## FAQ

**Q: Can a teacher delete their own results?**
A: No. Once exam is approved, only admin can modify status.

**Q: Can parents see draft exam results?**
A: No. Parents only see approved results. Draft exams are hidden completely.

**Q: What if there's an error in approved results?**
A: Admin must unapprove (future feature), correct, then re-approve.

**Q: Can a student see other student's marks?**
A: No. Parent portal only shows their own child's results.
