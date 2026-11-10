# Extending shipit

This page is for authors of Emacs packages that use the hook points of shipit: the variables and functions that it offers to other packages. The README at <https://github.com/Daskeladden/shipit#extending-shipit> has the full tables of hook points. The six examples below build one small package from top to bottom. Your init file loads it from `shipit-init-hook`, which runs at the end of `shipit-init`:

```elisp
(add-hook 'shipit-init-hook (lambda () (require 'my-notes)))
```

## The package

The package `my-notes` keeps private notes on the lines of a pull request. It keeps the notes in memory, in a plain variable, so they are gone after Emacs stops. Put the code of the six examples in the file `my-notes.el`, in a directory of your `load-path`:

```elisp
;;; my-notes.el --- Private notes on pull requests  -*- lexical-binding: t; -*-

;; The code of the six examples goes here, in order.

(provide 'my-notes)
;;; my-notes.el ends here
```

Each example uses the code of the examples before it. A name with two dashes, such as `my-notes--place`, is a helper inside the package.

## 1. A section of your own

`shipit-buffer-ready-hook` runs in a pull request buffer after each refresh, once all sections are drawn. The function `my-notes-insert-section` adds the section My notes at the end of the buffer. The section lists the notes of this pull request, or it says that there are none. The depth 90 in `add-hook` runs the function after the functions of shipit. So My notes comes after the sections that they add. `shipit-register-dwim-handler` gives `M-;` an action in this section. Its first function answers whether point is in the section. Its second function is the action.

```elisp
(require 'magit-section)
(require 'seq)

(defvar my-notes-all nil
  "All notes, newest first, as an alist of (PLACE . TEXT).
PLACE is a list of the repository, the number of the pull request,
the file and the line.")

(defun my-notes--of-this-pr ()
  "The notes of the pull request of this buffer."
  (seq-filter (lambda (note)
                (equal (seq-take (car note) 2)
                       (list shipit-buffer-repo shipit-buffer-pr-number)))
              my-notes-all))

(defun my-notes-insert-section ()
  "Add the section My notes at the end of the pull request buffer."
  (let ((inhibit-read-only t)
        (magit-insert-section--parent magit-root-section)
        (notes (my-notes--of-this-pr)))
    (save-excursion
      (goto-char (point-max))
      (magit-insert-section (my-notes)
        (magit-insert-heading "My notes")
        (unless notes (insert "   No notes\n"))
        (dolist (note notes)
          (insert (format "   %s:%s  %s\n"
                          (nth 2 (car note)) (nth 3 (car note)) (cdr note))))))))

(add-hook 'shipit-buffer-ready-hook #'my-notes-insert-section 90)

(defun my-notes-delete-all ()
  "Delete all notes of this pull request, after a question."
  (when (y-or-n-p "Delete all notes of this pull request? ")
    (setq my-notes-all (seq-difference my-notes-all (my-notes--of-this-pr)))
    (shipit-buffer-refresh)))

(with-eval-after-load 'shipit-pr-actions
  (shipit-register-dwim-handler
   'my-notes (lambda () (magit-section-match 'my-notes)) #'my-notes-delete-all))
```

Open a pull request. The section My notes is at the end of the buffer, and `g` draws it again. In this section, `M-;` asks a question and then deletes all notes of the pull request. In other sections, `M-;` does what shipit always does there.

## 2. A note on a line of a diff

`shipit-diff-line-actions` adds choices to the menu that `M-;` shows on a line of a diff. The choice "Add a note" reads the text of a note and keeps it with its place. An overlay shows the note under its line. An overlay is text that Emacs shows in a buffer without a change to the text of the buffer. With the property `evaporate`, the overlay goes away together with its line. A redraw of Files Changed, or of the diff of one file, removes the lines and their overlays. After these redraws, shipit runs `shipit-files-section-refreshed-hook` or `shipit-file-diff-refreshed-hook`. On both hooks, `my-notes-show` shows the notes again.

```elisp
(defun my-notes--place (pos)
  "The place of the diff line at POS: repository, pull request, file, line."
  (mapcar (lambda (property) (get-text-property pos property))
          '(shipit-repo shipit-pr-number shipit-file-path shipit-line-number)))

(defun my-notes--line-start (place)
  "The start of the line of PLACE in this buffer, or nil if it is not drawn."
  (let ((pos (point-min)))
    (while (and pos (not (equal place (my-notes--place pos))))
      (setq pos (next-single-property-change pos 'shipit-line-number)))
    pos))

(defun my-notes--show (note)
  "Show NOTE under its line, if this buffer draws the line.  Move point."
  (let ((start (my-notes--line-start (car note))))
    (when start
      (goto-char start)
      (let ((overlay (make-overlay start (line-end-position))))
        (overlay-put overlay 'my-notes note)
        (overlay-put overlay 'evaporate t)
        (overlay-put overlay 'after-string (concat "\n      Note: " (cdr note)))))))

(defun my-notes-show ()
  "Show the notes of this pull request under their lines."
  (dolist (overlay (overlays-in (point-min) (point-max)))
    (when (overlay-get overlay 'my-notes)
      (delete-overlay overlay)))
  (save-excursion
    (mapc #'my-notes--show (my-notes--of-this-pr))))

(defun my-notes-add (text)
  "Add a note with TEXT to the line of the diff at point."
  (interactive (list (read-string "Note: ")))
  (let ((place (my-notes--place (point))))
    (unless (nth 3 place)
      (user-error "Notes go on lines of the new file only"))
    (push (cons place text) my-notes-all)
    (my-notes-show)))

(add-hook 'shipit-files-section-refreshed-hook #'my-notes-show)
(add-hook 'shipit-file-diff-refreshed-hook #'my-notes-show)

(with-eval-after-load 'shipit-pr-actions
  (add-to-list 'shipit-diff-line-actions '("Add a note" . my-notes-add)))
```

Open the diff of a file, put point on a line and press `M-;`. Choose "Add a note" and type the text. The note shows under the line. It comes back after a change of the filter of Files Changed, and after you add a comment to the file. The notes come back only in the diffs that are open during the redraw. After `g`, the section My notes lists the notes, but the lines show them again only after the next redraw.

## 3. `k` and `RET` on a line with a note

`k` deletes the comment at point, and `RET` opens the file at point. First, each key calls the functions of a list: `shipit-delete-at-point-functions` for `k` and `shipit-open-at-point-functions` for `RET`. A function that handles point returns non-nil, and then shipit does nothing more. If the line at point shows a note, these functions delete the note or show it in the echo area.

```elisp
(defun my-notes--at-point ()
  "The note that the line at point shows, or nil."
  (seq-some (lambda (overlay) (overlay-get overlay 'my-notes))
            (overlays-in (line-beginning-position) (line-end-position))))

(defun my-notes-delete-at-point ()
  "Delete the note of the line at point.  Return nil if it has none."
  (let ((note (my-notes--at-point)))
    (when note
      (setq my-notes-all (delq note my-notes-all))
      (my-notes-show)
      (message "Deleted the note")
      t)))

(defun my-notes-echo-at-point ()
  "Show the note of the line at point in the echo area.
Return nil if the line has no note."
  (let ((note (my-notes--at-point)))
    (when note
      (message "Note: %s" (cdr note))
      t)))

(add-hook 'shipit-delete-at-point-functions #'my-notes-delete-at-point)
(add-hook 'shipit-open-at-point-functions #'my-notes-echo-at-point)
```

On a line with a note, `k` deletes the note and `RET` shows it in the echo area. On a line without a note, the two keys do what they always do.

## 4. A filter for Files Changed

`shipit-files-show-only-filters` is a list of filters for Files Changed. Each filter has a mode, a description and a predicate, which is a function that answers yes or no. The predicate gets the name of a file and returns non-nil for a file to show. The command `my-notes-show-only` turns the filter on. `shipit-files-section-shown-hook` runs each time Files Changed opens. Then, and after each redraw, `my-notes-mark-files` marks the heading of each file with a note.

```elisp
(defun my-notes--file-has-note-p (file)
  "Non-nil if FILE has a note in the pull request of this buffer."
  (seq-some (lambda (note) (equal file (nth 2 (car note))))
            (my-notes--of-this-pr)))

(defun my-notes-show-only ()
  "Show only the files with a note in Files Changed."
  (interactive)
  (shipit-files-show-only 'my-notes))

(with-eval-after-load 'shipit-file-filter
  (add-to-list 'shipit-files-show-only-filters
               (list 'my-notes "files with notes" #'my-notes--file-has-note-p)))

(defun my-notes-mark-files ()
  "Mark the heading of each file in Files Changed that has a note."
  (remove-overlays (point-min) (point-max) 'my-notes-mark t)
  (let ((files (text-property-any (point-min) (point-max) 'shipit-pr-files t)))
    (dolist (file (and files (oref (magit-section-at files) children)))
      (when (my-notes--file-has-note-p (oref file value))
        (let* ((end (save-excursion (goto-char (oref file start)) (line-end-position)))
               (overlay (make-overlay (1- end) end)))
          (overlay-put overlay 'my-notes-mark t)
          (overlay-put overlay 'evaporate t)
          (overlay-put overlay 'after-string "  [note]"))))))

(add-hook 'shipit-files-section-shown-hook #'my-notes-mark-files)
(add-hook 'shipit-files-section-refreshed-hook #'my-notes-mark-files)
```

Run `M-x my-notes-show-only`. Files Changed then shows only the files with a note, and its filter line says "files with notes". The heading of each of these files ends with `[note]`. To see all files again, press `f` in Files Changed and then `x`.

## 5. A name for a new branch

`shipit-branch-name-suggester` holds a function that suggests the name of a new branch. Before `shipit-worktree-move-work` moves new work from the default branch to a worktree, it asks this function for a name. The function gets a text that describes the work, and a callback. The callback is a function that the suggester calls with the name, or with nil.

```elisp
(defun my-notes-suggest-branch (description callback)
  "Call CALLBACK with a branch name from the first line of DESCRIPTION.
The name joins the first four words of the line, in lower case."
  (let ((words (split-string (car (split-string description "\n"))
                             "[^[:alnum:]]+" t)))
    (funcall callback (and words (mapconcat #'downcase (seq-take words 4) "-")))))

(setq shipit-branch-name-suggester #'my-notes-suggest-branch)
```

The first line of the description is the subject of the newest commit. Commit "Boil water for tea and coffee" on the default branch, and run `M-x shipit-worktree-move-work`. The command offers the name `boil-water-for-tea`, and you can change it before you accept it.

## 6. After a new issue

`shipit-issue-created-hook` runs after shipit creates an issue. Each function gets the number or the key of the issue, and the repository. This function puts the number or the key in the kill ring, the list of text that Emacs can paste.

```elisp
(defun my-notes-copy-issue (issue _repo)
  "Put ISSUE, the number or the key of a new issue, in the kill ring."
  (kill-new (format "%s" issue)))

(add-hook 'shipit-issue-created-hook #'my-notes-copy-issue)
```

Run `M-x shipit-create-issue`, give the issue a title and press `C-c C-c`. After shipit creates the issue, `C-y` pastes its number or its key, for example into the text of a new note.
