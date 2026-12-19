<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rsjgrtbnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rsjgrtbnh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-dashed-minus" {...props}></Icon>
