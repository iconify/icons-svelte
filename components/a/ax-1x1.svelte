<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/svjwwdb4x.css';
import '../../css/i/ihqfj4mfn.css';
import '../../css/o/ohs7m0bqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="svjwwdb4x"/><path class="ihqfj4mfn"/><path class="ohs7m0bqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ax-1x1" {...props}></Icon>
