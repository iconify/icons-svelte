<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hon1u38tm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="hon1u38tm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:temps-dark" {...props}></Icon>
