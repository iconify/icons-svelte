<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xnx461efp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xnx461efp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-left-right" {...props}></Icon>
