<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r5pe9_bwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r5pe9_bwc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:article-2" {...props}></Icon>
