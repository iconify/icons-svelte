<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g8jsmk0ph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g8jsmk0ph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:chevron-double-right" {...props}></Icon>
