<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x6hkx7bib.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x6hkx7bib"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pause-circle-bold" {...props}></Icon>
