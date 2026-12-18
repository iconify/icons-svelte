<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/su_3xab2w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="su_3xab2w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chart-pie-dollar" {...props}></Icon>
