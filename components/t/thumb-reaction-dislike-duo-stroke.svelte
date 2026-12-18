<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dtdy59spg.css';
import '../../css/s/s0vg9ac4a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dtdy59spg"/><path class="s0vg9ac4a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-dislike-duo-stroke" {...props}></Icon>
