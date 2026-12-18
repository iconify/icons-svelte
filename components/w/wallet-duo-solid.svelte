<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vqgqo21na.css';
import '../../css/k/k6y_dpblv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vqgqo21na"/><path class="k6y_dpblv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:wallet-duo-solid" {...props}></Icon>
