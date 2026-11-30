<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fzd-zfwgv.css';
import '../../css/b/boz1ay-3b.css';
import '../../css/v/vschjtbow.css';
import '../../css/a/a3r83ly1q.css';
import '../../css/e/eykm76bhz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fzd-zfwgv"/><path class="boz1ay-3b"/><path class="vschjtbow"/><path class="a3r83ly1q"/><path class="eykm76bhz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-digit" {...props}></Icon>
