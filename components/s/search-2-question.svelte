<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mcr4ahb5h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mcr4ahb5h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-2-question" {...props}></Icon>
