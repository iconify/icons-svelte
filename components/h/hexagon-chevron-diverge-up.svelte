<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h5c7e_q9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h5c7e_q9m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-chevron-diverge-up" {...props}></Icon>
