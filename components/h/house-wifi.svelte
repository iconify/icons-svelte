<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/z/zby4q2ppn.css';
import '../../css/u/uj7yo4ubo.css';
import '../../css/m/ms923h_zs.css';
import '../../css/g/gu--8gbxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="wm-shadow zby4q2ppn"/><path class="uj7yo4ubo wm-shadow"/><path class="ms923h_zs"/><path class="gu--8gbxs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:house-wifi" {...props}></Icon>
