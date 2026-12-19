<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/usc1ucb2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="usc1ucb2o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-corner-chevron-down-right" {...props}></Icon>
