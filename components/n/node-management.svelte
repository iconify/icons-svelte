<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oki4d-emq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oki4d-emq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:node-management" {...props}></Icon>
