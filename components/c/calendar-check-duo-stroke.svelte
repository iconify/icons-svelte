<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o72yvpbke.css';
import '../../css/m/m5pz3y6hx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o72yvpbke"/><path class="m5pz3y6hx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:calendar-check-duo-stroke" {...props}></Icon>
