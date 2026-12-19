<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o85_czbef.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o85_czbef"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-2-bold" {...props}></Icon>
