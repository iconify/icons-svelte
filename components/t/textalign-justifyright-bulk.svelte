<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lve9hubbw.css';
import '../../css/a/aoz5lcbiw.css';
import '../../css/p/p5yhjj79m.css';
import '../../css/p/p0egymq1h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lve9hubbw"/><path class="aoz5lcbiw"/><path class="p5yhjj79m"/><path class="p0egymq1h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-justifyright-bulk" {...props}></Icon>
