This module demonstrate communication between two fragments: 
- `HeadlinesFragment`: `ListFragment`, displays headlines of articles
- `ArticleFragment`: `Fragment`, displays article, corresponding to headline position

both fragments are self contained and modular thus, can be used separately (for small screen) or side by side (for big screen)

To allow a Fragment to communicate, Activity must implement this interface:

`    public interface OnHeadlineSelectedListener {
        public void onArticleSelected(int position);
    }`

The Fragment captures the interface implementation during its onAttach() lifecycle method and can then call the Interface methods in order to communicate with the Activity.