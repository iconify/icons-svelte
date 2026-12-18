<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hngrg1boy.css';
import '../../css/y/yqd4hlbbh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hngrg1boy"/><path class="yqd4hlbbh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chat-duo-solid" {...props}></Icon>
