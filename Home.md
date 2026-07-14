# 🚀 Run the Page Locally Using Jekyll

Follow these steps in order to get the site running on your machine for the first time.

## 1. Install Ruby

Install Ruby by following the instructions [here](https://www.ruby-lang.org/en/documentation/installation/).

## 2. Clone the Repository

```bash
git clone https://github.com/postechsv/postechsv.github.io
cd postechsv.github.io
```

## 3. Update RubyGems and Install Jekyll

Before running the server, make sure your gem environment is up to date.
(An outdated RubyGems or Jekyll version is a common reason `jekyll serve` fails right after a fresh setup.)

```bash
gem update --system
sudo gem install jekyll
sudo gem install rouge
```

If you run into installation errors at this step (e.g. permission issues or a Ruby version mismatch), check the official Jekyll installation guide [here](https://jekyllrb.com/docs/installation/).

## 4. Run the Server

```bash
jekyll serve
```

Once started, open your browser and go to `http://localhost:4000` to view the site.

---

# 🔄 Update Workflow

## 1. Create a New Branch

Once you've cloned the repository (see step 2 above), create a branch with your name:

```bash
git checkout -b yourname
```

## 2. Make Changes and Push

😊 ...make your awesome edits...

```bash
git add .
git commit -m "Awesome change"
git push origin yourname
```

## 3. Submit a Pull Request on GitHub

Open GitHub and create a **Pull Request** from your branch.  
Once submitted, just wait for approval 👍

<img width="800" height="136" alt="image" src="https://github.com/user-attachments/assets/e4779023-79c2-4420-9539-64cf35c69554" />

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/6784431a-b675-434b-a849-70eb875f2ee9" />

## 4. Clean Up After Merge

Once your PR is merged, you can delete your working branch locally and remotely:

```bash
git branch -D yourname
git push origin --delete yourname
```