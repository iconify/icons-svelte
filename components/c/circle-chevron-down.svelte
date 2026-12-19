<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x6m358v_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x6m358v_q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-down" {...props}></Icon>
