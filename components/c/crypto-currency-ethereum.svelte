<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zh_xebbcb.css';
import '../../css/q/qe3aczbcu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zh_xebbcb"/><path class="qe3aczbcu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-ethereum" {...props}></Icon>
