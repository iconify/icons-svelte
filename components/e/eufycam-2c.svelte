<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ztre-jblr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ztre-jblr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:eufycam-2c" {...props}></Icon>
