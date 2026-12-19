<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xujmvtb9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xujmvtb9s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-horiz-distribute-center" {...props}></Icon>
