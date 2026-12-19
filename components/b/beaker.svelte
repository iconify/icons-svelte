<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jjm0p9kjq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jjm0p9kjq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:beaker" {...props}></Icon>
