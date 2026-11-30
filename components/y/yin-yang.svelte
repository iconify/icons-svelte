<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jiattgb8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jiattgb8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:yin-yang" {...props}></Icon>
