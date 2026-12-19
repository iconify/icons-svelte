<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aq6uv3rwl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aq6uv3rwl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:certificate-2" {...props}></Icon>
