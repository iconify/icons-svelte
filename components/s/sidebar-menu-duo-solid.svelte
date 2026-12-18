<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ybnobueqd.css';
import '../../css/i/inxptqqqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ybnobueqd"/><path clip-rule="evenodd" class="inxptqqqo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sidebar-menu-duo-solid" {...props}></Icon>
