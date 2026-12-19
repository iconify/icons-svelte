<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/i/imfoshban.css';
import '../../css/c/cr68u7bov.css';
import '../../css/t/td2iudb5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="imfoshban"/><path class="cr68u7bov"/><path class="td2iudb5j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:send-arrow" {...props}></Icon>
