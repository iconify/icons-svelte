<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/ppag8p7bm.css';
import '../../css/y/yg5l9nbgi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ppag8p7bm"/><path class="yg5l9nbgi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:link-chain-horizontal-duo-stroke" {...props}></Icon>
