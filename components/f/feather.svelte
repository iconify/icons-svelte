<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/a/aih0p4bvr.css';
import '../../css/i/iw0alk0kc.css';
import '../../css/w/wg-tzccqp.css';
import '../../css/h/h_qbrubcq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="aih0p4bvr wm-shadow"/><path class="iw0alk0kc wm-shadow"/><path class="wg-tzccqp"/><path class="h_qbrubcq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:feather" {...props}></Icon>
