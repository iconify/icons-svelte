<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ng_dnybqj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ng_dnybqj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:eaved-gabled-building-with-chimney-and-door-in-water" {...props}></Icon>
