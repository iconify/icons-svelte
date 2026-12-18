<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/d/d6vkfjbwg.css';
import '../../css/h/h30g5-bvb.css';
import '../../css/s/saee3heis.css';
import '../../css/i/izlowrb2j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="d6vkfjbwg"/><path class="h30g5-bvb"/><path class="saee3heis"/><path class="izlowrb2j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:thermometer-snowflake" {...props}></Icon>
