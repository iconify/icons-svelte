<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/w/wj1mul2ge.css';
import '../../css/e/eoch7bbbp.css';
import '../../css/s/sup-cen7f.css';
import '../../css/x/xbhpxzqze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="wj1mul2ge wm-shadow"/><path class="eoch7bbbp wm-shadow"/><path class="sup-cen7f"/><path class="xbhpxzqze"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:bird" {...props}></Icon>
