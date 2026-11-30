<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fl-n6ob_e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fl-n6ob_e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:aspect-quintile" {...props}></Icon>
