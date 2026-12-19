<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bv59r--8l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bv59r--8l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-cross-line-2" {...props}></Icon>
