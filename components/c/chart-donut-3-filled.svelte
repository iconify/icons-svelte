<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y60yhthzb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y60yhthzb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:chart-donut-3-filled" {...props}></Icon>
