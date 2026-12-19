<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fwk7h6bwr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fwk7h6bwr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-roof-line-vert-short" {...props}></Icon>
