<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gqm8_pbpr.css';
import '../../css/f/fwvcy3bxb.css';
import '../../css/e/eecky977a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gqm8_pbpr"/><path class="fwvcy3bxb"/><path class="eecky977a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:simcard-3-bulk" {...props}></Icon>
