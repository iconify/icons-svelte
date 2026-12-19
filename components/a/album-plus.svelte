<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qgkjp2bju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qgkjp2bju"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:album-plus" {...props}></Icon>
