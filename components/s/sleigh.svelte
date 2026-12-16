<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/b/b7p7vlbse.css';
import '../../css/e/ep3emndvi.css';
import '../../css/u/uswrxebns.css';
import '../../css/f/fs34dhbgr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="b7p7vlbse wm-shadow"/><path class="ep3emndvi wm-shadow"/><path class="uswrxebns"/><path class="fs34dhbgr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:sleigh" {...props}></Icon>
