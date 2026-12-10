<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/om83lcbzn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="om83lcbzn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:guitar-electric-thin" {...props}></Icon>
