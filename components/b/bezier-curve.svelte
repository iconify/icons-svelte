<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jfxa3xbos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jfxa3xbos"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bezier-curve" {...props}></Icon>
