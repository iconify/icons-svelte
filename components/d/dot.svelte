<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vx3tqhbym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vx3tqhbym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:dot" {...props}></Icon>
