<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-v7jg3bw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l-v7jg3bw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-close" {...props}></Icon>
