<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ahbe9zb_h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ahbe9zb_h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:car-door" {...props}></Icon>
