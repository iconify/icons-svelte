<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s1l1u5big.css';
import '../../css/w/wxb7t2bdm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s1l1u5big"/><path class="wxb7t2bdm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:heart-duo-stroke" {...props}></Icon>
