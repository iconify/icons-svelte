<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni_3nifqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni_3nifqu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:trigram-thunder" {...props}></Icon>
