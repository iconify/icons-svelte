<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ij8cjcbse.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ij8cjcbse"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-up" {...props}></Icon>
