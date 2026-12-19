<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vge_18b0x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vge_18b0x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-arrow-left-corner" {...props}></Icon>
