<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hkhfkulpd.css';
import '../../css/q/qx62ifapo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hkhfkulpd"/><path class="qx62ifapo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-solana-duo-stroke" {...props}></Icon>
