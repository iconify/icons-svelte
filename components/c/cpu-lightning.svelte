<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilwc_pa7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ilwc_pa7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cpu-lightning" {...props}></Icon>
