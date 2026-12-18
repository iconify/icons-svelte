<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fwcu9sb1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="fwcu9sb1w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:nft-solid" {...props}></Icon>
