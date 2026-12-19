<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r2yyp8gto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r2yyp8gto"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brush" {...props}></Icon>
