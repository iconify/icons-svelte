<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lt242bbrb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lt242bbrb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-circle-right-bold" {...props}></Icon>
