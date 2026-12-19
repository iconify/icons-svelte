<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q7u_dpbzx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q7u_dpbzx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:book-open-3" {...props}></Icon>
