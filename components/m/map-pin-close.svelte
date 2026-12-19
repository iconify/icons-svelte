<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q6nklnh4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q6nklnh4f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-close" {...props}></Icon>
