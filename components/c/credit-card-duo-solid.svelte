<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kbdpb2-ln.css';
import '../../css/e/e0agzo0rg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kbdpb2-ln"/><path class="e0agzo0rg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:credit-card-duo-solid" {...props}></Icon>
