<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f6d7hvbpv.css';
import '../../css/p/py_4ttbhs.css';
import '../../css/u/uzn5r62ue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f6d7hvbpv"/><path class="py_4ttbhs"/><path class="uzn5r62ue"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:harmony-one-bulk" {...props}></Icon>
