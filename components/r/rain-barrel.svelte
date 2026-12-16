<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ao4t0vygv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ao4t0vygv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:rain-barrel" {...props}></Icon>
