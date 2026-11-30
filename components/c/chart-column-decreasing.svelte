<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/z0b6c2ukf.css';
import '../../css/s/sby2hj0hk.css';
import '../../css/e/ezf1a9bqf.css';
import '../../css/i/iriy5nb6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="z0b6c2ukf"/><path class="sby2hj0hk"/><path class="ezf1a9bqf"/><path class="iriy5nb6m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-column-decreasing" {...props}></Icon>
