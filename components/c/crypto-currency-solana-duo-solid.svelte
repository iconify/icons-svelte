<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9psgzbtf.css';
import '../../css/z/zsof1lw4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="r9psgzbtf"/><path class="zsof1lw4z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-solana-duo-solid" {...props}></Icon>
