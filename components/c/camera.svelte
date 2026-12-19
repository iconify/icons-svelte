<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oqari_-jn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oqari_-jn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:camera" {...props}></Icon>
