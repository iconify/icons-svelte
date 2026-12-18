<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/syqpd8brq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="syqpd8brq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-solana" {...props}></Icon>
