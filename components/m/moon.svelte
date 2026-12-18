<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qh3dplb1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qh3dplb1q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:moon" {...props}></Icon>
