<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u4htnu9nk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u4htnu9nk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-down-right" {...props}></Icon>
