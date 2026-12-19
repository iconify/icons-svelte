<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xnt2rbcym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xnt2rbcym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-off" {...props}></Icon>
