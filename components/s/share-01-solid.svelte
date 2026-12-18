<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bxb_83bgp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bxb_83bgp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:share-01-solid" {...props}></Icon>
