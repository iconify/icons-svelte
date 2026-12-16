<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pf_m4mloo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pf_m4mloo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:contact-round-gloss" {...props}></Icon>
