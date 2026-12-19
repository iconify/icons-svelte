<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zgg06_bcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zgg06_bcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:maas" {...props}></Icon>
