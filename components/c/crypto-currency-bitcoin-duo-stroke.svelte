<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilg8zst8k.css';
import '../../css/j/jt72c2bga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ilg8zst8k"/><path class="jt72c2bga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-bitcoin-duo-stroke" {...props}></Icon>
