<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xc6h3s1ls.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xc6h3s1ls"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tag" {...props}></Icon>
