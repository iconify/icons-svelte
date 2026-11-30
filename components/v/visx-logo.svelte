<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yrppucb4p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yrppucb4p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:visx-logo" {...props}></Icon>
