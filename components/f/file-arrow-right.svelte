<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xxco2fbyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xxco2fbyo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-right" {...props}></Icon>
