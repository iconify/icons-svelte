<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/e/e0huyc-tk.css';
import '../../css/n/ntqvebb7i.css';
import '../../css/f/fwhvacbsa.css';
import '../../css/x/xujl8v3nv.css';
import '../../css/o/ov0muyhqq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="e0huyc-tk wm-shadow"/><path class="ntqvebb7i wm-shadow"/><path class="fwhvacbsa"/><path class="xujl8v3nv"/><path class="ov0muyhqq wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:server-crash" {...props}></Icon>
