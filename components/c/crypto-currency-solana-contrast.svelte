<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/esk_9fbkp.css';
import '../../css/m/meeo42bju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="esk_9fbkp"/><path class="meeo42bju"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crypto-currency-solana-contrast" {...props}></Icon>
