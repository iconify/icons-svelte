<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzk9njbpz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzk9njbpz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-vert-distribute-center" {...props}></Icon>
