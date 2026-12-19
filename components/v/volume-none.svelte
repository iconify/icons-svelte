<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eh85xh39r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eh85xh39r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:volume-none" {...props}></Icon>
