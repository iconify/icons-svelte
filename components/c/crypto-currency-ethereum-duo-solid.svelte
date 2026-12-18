<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f886z5bhy.css';
import '../../css/y/yusqf1ftf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f886z5bhy"/><path class="yusqf1ftf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-ethereum-duo-solid" {...props}></Icon>
