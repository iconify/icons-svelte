<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zn6-q3vxg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zn6-q3vxg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-down-line" {...props}></Icon>
