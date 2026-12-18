<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yuk2acc3v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yuk2acc3v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fullscreen-exit" {...props}></Icon>
