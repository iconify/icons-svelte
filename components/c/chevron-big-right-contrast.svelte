<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/du8l99e2s.css';
import '../../css/k/ktf1s6csc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="du8l99e2s"/><path class="ktf1s6csc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-big-right-contrast" {...props}></Icon>
