<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/x/xoj7bjbhb.css';
import '../../css/p/pvb1r4bvf.css';
import '../../css/i/iedsuseya.css';
import '../../css/p/pt-g5cctl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="wm-shadow xoj7bjbhb"/><path class="pvb1r4bvf wm-shadow"/><path class="iedsuseya"/><path class="pt-g5cctl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:app-window" {...props}></Icon>
