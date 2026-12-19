<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/u/uu17dac9b.css';
import '../../css/i/i9zqf6t1m.css';
import '../../css/p/piax71_iw.css';
import '../../css/c/cv4v4kbtp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="uu17dac9b"/><path class="i9zqf6t1m"/><path class="piax71_iw"/><path class="cv4v4kbtp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-book-twotone" {...props}></Icon>
