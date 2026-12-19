<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dndyxlb_w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dndyxlb_w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:droplet-dollar" {...props}></Icon>
