<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d1x7h-dtv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="d1x7h-dtv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:spell-check-fill" {...props}></Icon>
