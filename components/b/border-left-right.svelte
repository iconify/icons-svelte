<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fh94udttd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fh94udttd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-left-right" {...props}></Icon>
