<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rq3l82cui.css';
import '../../css/x/x7om7pb1b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rq3l82cui"/><path class="x7om7pb1b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-funnel-duo-stroke" {...props}></Icon>
