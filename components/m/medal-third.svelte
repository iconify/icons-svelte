<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s7-mno2wc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s7-mno2wc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:medal-third" {...props}></Icon>
