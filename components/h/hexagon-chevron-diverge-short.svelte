<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ntpdtkrbw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ntpdtkrbw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-chevron-diverge-short" {...props}></Icon>
