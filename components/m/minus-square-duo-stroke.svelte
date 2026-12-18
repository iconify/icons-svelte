<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lkfgyab7i.css';
import '../../css/y/yeynieo-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lkfgyab7i"/><path class="yeynieo-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:minus-square-duo-stroke" {...props}></Icon>
