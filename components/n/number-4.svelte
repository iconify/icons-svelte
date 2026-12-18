<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e1nftswgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e1nftswgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:number-4" {...props}></Icon>
