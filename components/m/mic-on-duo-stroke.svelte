<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1v3txbkn.css';
import '../../css/y/yvamnobmx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1v3txbkn"/><path class="yvamnobmx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:mic-on-duo-stroke" {...props}></Icon>
