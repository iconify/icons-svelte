<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/od7mh6bpm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="od7mh6bpm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:cilium" {...props}></Icon>
