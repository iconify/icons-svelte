<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/b/b0ar0ubgr.css';
import '../../css/b/bhzswqeuw.css';
import '../../css/r/rmx7gdb5a.css';
import '../../css/n/nooaxjb2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="b0ar0ubgr"/><path class="bhzswqeuw"/><path class="rmx7gdb5a"/><path class="nooaxjb2r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:user-lock" {...props}></Icon>
