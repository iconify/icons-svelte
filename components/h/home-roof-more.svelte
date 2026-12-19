<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/whp-bt3uk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="whp-bt3uk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:home-roof-more" {...props}></Icon>
