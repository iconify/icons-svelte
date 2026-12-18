<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0fp9qs8z.css';
import '../../css/z/zcneurbrj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0fp9qs8z"/><path class="zcneurbrj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-down-contrast" {...props}></Icon>
