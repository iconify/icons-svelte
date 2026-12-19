<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/c/c0uaquxim.css';
import '../../css/t/tvyw67aij.css';
import '../../css/w/wfnff9_mx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="c0uaquxim"/><path class="tvyw67aij"/><path class="wfnff9_mx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:login" {...props}></Icon>
