<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jf3rkgbrp.css';
import '../../css/y/yfs68or3w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jf3rkgbrp"/><path class="yfs68or3w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:framer-duo-solid" {...props}></Icon>
