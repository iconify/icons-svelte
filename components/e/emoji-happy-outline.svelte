<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/u/uvm_8hixw.css';
import '../../css/v/v26t-dqop.css';
import '../../css/b/bxjbw0bcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="uvm_8hixw"/><path class="v26t-dqop"/><path class="bxjbw0bcp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-happy-outline" {...props}></Icon>
