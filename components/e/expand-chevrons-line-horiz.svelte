<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wehtcbbpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wehtcbbpx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-chevrons-line-horiz" {...props}></Icon>
