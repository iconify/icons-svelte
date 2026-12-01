<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bgvbuibpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bgvbuibpb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:camera-rotate-filled" {...props}></Icon>
