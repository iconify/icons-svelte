<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/trsriubsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="trsriubsa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:nfc-filled" {...props}></Icon>
