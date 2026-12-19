<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r85aytb6l.css';
import '../../css/q/qzm6hxb2h.css';
import '../../css/q/q5orii75a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r85aytb6l"/><path class="qzm6hxb2h"/><path class="q5orii75a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pause-circle-bulk" {...props}></Icon>
