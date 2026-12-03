
[README.md](https://github.com/user-attachments/files/35777267/README.md)
MIT License

Copyright (c) [test_review.py](https://github.com/user-attachments/files/35777272/test_review.py)
2026 aireview contributorsfrom aireview.git import truncate_diff
from aireview.render import to_markdown
from aireview.review import parse_review


def test_parse_handles_code_fences_and_sorts():
    raw = '```json\n{"summary":"s","comments":[{"file":"a.py","line":1,"severity":"nit","message":"x"},{"file":"b.py","line":2,"severity":"high","message":"y"}]}\n```'
    r = parse_review(raw)
    assert r.comments[0].severity == "high"
    assert len(r.comments) == 2


def test_markdown_empty():
    r = parse_review('{"summary":"ok","comments":[]}')
    assert "No issues found" in to_markdown(r)


def test_truncate_on_file_boundary():
    diff = "diff --git a/a b/a\n" + "x" * 50 + "\ndiff --git a/b b/b\n" + "y" * 50
    out, cut = truncate_diff(diff, max_chars=80)
    assert cut and "b/b" not in out


Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

