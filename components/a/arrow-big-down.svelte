<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/isx9alh3t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="isx9alh3t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-down" {...props}></Icon>
