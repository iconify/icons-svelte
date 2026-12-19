<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lx8-iv8po.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lx8-iv8po"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-merge-left" {...props}></Icon>
