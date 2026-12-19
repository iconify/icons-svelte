<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p9f85bpst.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p9f85bpst"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-striped-simple" {...props}></Icon>
