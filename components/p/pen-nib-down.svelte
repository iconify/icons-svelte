<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q9q2anbfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="q9q2anbfb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pen-nib-down" {...props}></Icon>
