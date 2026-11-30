<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/z0b6c2ukf.css';
import '../../css/s/sfcw02sow.css';
import '../../css/e/ezf1a9bqf.css';
import '../../css/v/vf33k6wbx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="z0b6c2ukf"/><path class="sfcw02sow"/><path class="ezf1a9bqf"/><path class="vf33k6wbx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chart-column-increasing" {...props}></Icon>
