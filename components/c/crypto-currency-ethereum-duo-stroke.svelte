<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bkbd6gbrr.css';
import '../../css/p/pd6e0tbfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bkbd6gbrr"/><path class="pd6e0tbfj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-ethereum-duo-stroke" {...props}></Icon>
