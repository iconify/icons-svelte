<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r_b7v4svk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="r_b7v4svk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:line-weight-fill" {...props}></Icon>
