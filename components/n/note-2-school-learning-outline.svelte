<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/icb4leb1z.css';
import '../../css/u/un4jcyytc.css';
import '../../css/r/r0sxcbb7o.css';
import '../../css/m/m2mpwg9wv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="icb4leb1z"/><path class="un4jcyytc"/><path class="r0sxcbb7o"/><path class="m2mpwg9wv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note-2-school-learning-outline" {...props}></Icon>
