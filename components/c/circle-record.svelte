<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bza4rhecf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bza4rhecf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-record" {...props}></Icon>
