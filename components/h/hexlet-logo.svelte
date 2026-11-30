<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n3k547_xt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n3k547_xt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hexlet-logo" {...props}></Icon>
