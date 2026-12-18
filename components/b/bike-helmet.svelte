<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qlen0kbsq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qlen0kbsq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bike-helmet" {...props}></Icon>
