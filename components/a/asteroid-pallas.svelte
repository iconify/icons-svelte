<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hqa42_btf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hqa42_btf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:asteroid-pallas" {...props}></Icon>
