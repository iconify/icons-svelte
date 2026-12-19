<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e4huvq9ck.css';
import '../../css/e/exy8j5bme.css';
import '../../css/s/sg-x4pgho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e4huvq9ck"/><path class="exy8j5bme"/><path class="sg-x4pgho"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flash-slash-bulk" {...props}></Icon>
