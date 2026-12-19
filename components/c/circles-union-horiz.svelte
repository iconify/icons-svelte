<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xwc7kdb7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xwc7kdb7m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circles-union-horiz" {...props}></Icon>
