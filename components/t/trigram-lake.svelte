<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yacttq6vz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yacttq6vz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:trigram-lake" {...props}></Icon>
