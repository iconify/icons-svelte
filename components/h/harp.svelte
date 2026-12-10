<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2-ut9btr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="x2-ut9btr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:harp" {...props}></Icon>
