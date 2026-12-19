<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xwot686mi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xwot686mi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:package-3" {...props}></Icon>
