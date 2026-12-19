<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l_olh61qg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l_olh61qg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-down-left" {...props}></Icon>
