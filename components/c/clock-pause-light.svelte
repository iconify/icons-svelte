<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/og7340b-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="og7340b-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-pause-light" {...props}></Icon>
