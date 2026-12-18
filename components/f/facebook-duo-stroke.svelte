<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vfj1v-xjn.css';
import '../../css/u/uq3b3jrsg.css';
import '../../css/p/pxs-ddbvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vfj1v-xjn"/><path class="uq3b3jrsg"/><path class="pxs-ddbvh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:facebook-duo-stroke" {...props}></Icon>
