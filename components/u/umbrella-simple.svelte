<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d0sgmzbeq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d0sgmzbeq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:umbrella-simple" {...props}></Icon>
