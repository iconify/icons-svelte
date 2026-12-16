<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w6vye9bds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w6vye9bds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-heater" {...props}></Icon>
