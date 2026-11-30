<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zrhf_kbjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zrhf_kbjh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:point-part-of-fortune" {...props}></Icon>
