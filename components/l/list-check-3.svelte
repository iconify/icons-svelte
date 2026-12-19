<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z0nfbebiz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z0nfbebiz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:list-check-3" {...props}></Icon>
