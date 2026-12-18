<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ewgoc1roz.css';
import '../../css/m/motu5gz9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ewgoc1roz"/><path class="motu5gz9d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-usdc-duo-stroke" {...props}></Icon>
