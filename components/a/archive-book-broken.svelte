<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/c/c5f1xpbhd.css';
import '../../css/v/ve1myjbsk.css';
import '../../css/m/mjdvq_bkw.css';
import '../../css/c/cduf3lblh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="c5f1xpbhd"/><path class="ve1myjbsk"/><path class="mjdvq_bkw"/><path class="cduf3lblh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-book-broken" {...props}></Icon>
