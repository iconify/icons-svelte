<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/whikf88pr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="whikf88pr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-nightingale" {...props}></Icon>
