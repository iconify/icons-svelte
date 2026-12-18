<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k2teu42yf.css';
import '../../css/n/ncjpk3f3i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k2teu42yf"/><path class="ncjpk3f3i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:minus-circle-contrast" {...props}></Icon>
