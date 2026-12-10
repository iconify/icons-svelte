<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rexyu6jiz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="rexyu6jiz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-warning" {...props}></Icon>
