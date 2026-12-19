<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sqii1b4bi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sqii1b4bi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:autoencoder" {...props}></Icon>
