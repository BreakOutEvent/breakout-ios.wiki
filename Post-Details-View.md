You can present a details view for a posting like in the example below.

You have to pass a BOPost object to the controller!!!

    let storyboard: UIStoryboard = UIStoryboard(name: "Main", bundle: nil)
    let postingDetailsTableViewController: PostingDetailsTableViewController = storyboard.instantiateViewControllerWithIdentifier("PostingDetailsTableViewController") as!     PostingDetailsTableViewController
    postingDetailsTableViewController.posting = (fetchedResultsController.objectAtIndexPath(indexPath) as! BOPost)
    self.navigationController?.pushViewController(postingDetailsTableViewController, animated: true)