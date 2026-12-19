<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pq_0x8tvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pq_0x8tvx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-rhombus-horiz" {...props}></Icon>
