<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilyb2cb2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ilyb2cb2b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tiger-data-light" {...props}></Icon>
